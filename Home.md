# Interval GC

## Contents

- [Overview](#overview)
- [Scope](#scope)
- [Architectural Design](#architectural-design)
- [Design Rationale](#design-rationale)
- [Testing Plan](#testing-plan)
- [Trade-offs and Potential Problems](#trade-offs-and-potential-problems)
- [Future Work](#future-work)
- [Glossary](#glossary)

## Overview

We implemented interval compaction on top of the earlier garbage collection (called "Regular GC").

While performing the interval compaction, we unlink the undo records that are being compacted, and then push it into the deallocate queue. The compacted record gets inserted into the version chain thus shortening its length. The compacted record lies in a buffer internal to the GC.

The deallocation is basically the same as the Regular GC (with a minor change for handling varlens). 

## Scope

We mostly made changes in the `garbage_collector.h` and `garbage_collector.cpp` files, specifically the `ProcessUnlinkQueue` function. We are not adding any new files.

## Architectural Design

### The Interval Algorithm for compacting and unlinking

Right now there are two important lists for consideration:
- Active Transactions List (AT): List with timestamps of all active transactions.
- Version Chain (C): For each tuple, there is a version chain. We have overloaded this to mean the version chain itself, and also the list of the timestamps of the versions.

Note that both these lists are sorted in descending order of the timestamps. In Terrier, the Version Chain is stored in N2O (Newest to Oldest) order, so we don’t have to sort it. But, the Active Transactions list is unsorted and there are no guarantees on the ordering, so we sort it using C++ STL’s sort function.

Just a reminder, for Interval GC  we are **not** going to consider versions that are:
- **Uncommitted**: because if we do decide to implement this, partial rollbacks will further complicate things. To simplify things, we know that new versions are only appended at the head of the chain, and there won’t be an uncommitted version after a committed version (Related: First Writer Wins semantics). So, we simply move the pointer along till we have the newest committed version.
- **Head of the chain**: Tuples are updated in-place in a table in Terrier. Also, each tuple will have a corresponding pointer (called the version_ptr) to the newest version in its version chain. Collecting this newest version (the ‘head’ of the chain) is a problem because active transactions could be trying to insert a new version here, and so, collecting this is not worth the performance penalty. We perform regular GC for this, that is, collect the ‘head’ version if it is older than the oldest active transaction. (This is done after the Interval GC so that we only have to do CAS once on the head.)

What delta records/versions/undo records can we compact? Under Snapshot Isolation, a transaction needs the snapshot of the database at its start time. To compute this snapshot, it needs all the delta records that have been appended after it started. Thus, we can compact all the delta records visible between two ‘consecutive’ transactions. The diagram below illustrates this. 

[![Compacted Records](https://user-images.githubusercontent.com/6085092/55747334-01ed1c00-5a0a-11e9-9102-896f5e0b5a6e.png)](https://docs.google.com/drawings/d/11As75k68dMEB4uVj0CFNaNDas3HohOpWnhcxpl3dJgc/edit?usp=sharing)

### Details of the Interval GC algorithm:
In short, the interval GC algorithm tries to minimize the number of delta records that any active transaction sees. The only delta records that make sense for us to keep are those that lie between two active transactions. So, we iterate the active transactions list which is sorted according to descending order of their start times, and compact all delta records whose commit times lie between any two consecutive transactions. Moreover, like regular GC, we can unlink all delta records that are older than the oldest active timestamp.

Consider iterating through the version chain (in N2O order) at the same time that we are iterating through the active transactions list. Since we cannot compact the versions as we iterate through the version chain, because of variable sizes of delta records, we have to do a two-pass algorithm. What that means is, as we iterate through the version chain, we conceptually create a list of versions which are potentially compact-able and when the interval finishes, then in the second pass we iterate the potentially compact-able list and do the unlinking and compaction.

For the iteration on the version chain, consider two undo records in the version chain: curr and next (next follows curr). Any active transaction AT_i can be classified into one of three cases:
 
[![Three cases for AT_i](https://user-images.githubusercontent.com/6085092/55747858-42996500-5a0b-11e9-8221-65a32aabcdea.png)](https://drive.google.com/open?id=1Fh-sDnLNsN2RyQNxJvuab-gTKfcS_BQUtkBhlrsaUOc)

**Case I**: curr is older than AT_i 

In this case, curr does not affect AT_i  and so we can move to the next active transaction, AT_i+1.

**Case II**: AT_i is older than next

This means that AT_i has a dependence on next. But there is a chance that AT_i depends on a lot of other tuples as well, and so, we might have to compact it. Right now, we cannot take a decision. So here, we simply add next to our potentially compact-able list and move curr and next one step ahead in the version chain.

**Case III**: AT_i is older than curr but newer than next

This means that we can compact all the delta records in our _potentially compact-able list_, assuming that there is more than one record in that list (otherwise it doesn’t make any sense to compact). Then we also move curr one step ahead in the version chain, because we know that it is the last delta record before AT_i and so its interval cannot be compacted any further. And since the previous interval ended, we can start the new interval starting with the next pointer.

## Design Rationale

### Design Decision: Where to store the compacted undo records?

We had a choice:
- Inside specific buffers in the GC
  - But then additional logic for the buffers
- In an internal transaction 
  - which would reuse most of the earlier GC transaction logic

Decision: GC Internal Undo Buffers

Reason: Internal Transaction messes with Transaction Semantics

### Issue: Race Condition when doing aborts

There was a race when a transaction writes some versions and then aborts, while the garbage collector collects the committed version which was linked to by the uncommitted version. The table is left with a pointer to an unlinked version. This is illustrated by the diagram below:

[![Abort Race Condition Illustration](https://user-images.githubusercontent.com/6085092/55748701-534ada80-5a0d-11e9-9c33-1e432c7f9c64.png)](https://drive.google.com/open?id=19Q-w75UGi-AYxifMWbwY9NbS3klaDUWELGY0s8muhug)

To fix this we don't compact the first committed version in the chain. (We were not compacting uncommitted versions, and the head of the chain earlier) 

## Testing Plan

We plan to use the existing gc test cases (both large and small), and extend the small gc tests to test interval gc specifically.

## Trade-offs and Potential Problems

### Is Interval compaction really worth it?

We created a benchmark which started an OLAP transaction that did multiple scans of a table with 100k tuples. In that table, there was a 1k hotspot, and every OLAP scan there were 1k updates to every tuple in the hotspot. The benchmark shows that the normal GC version chain length increased linearly for the Regular GC, but it was almost constant for Interval GC, and was a very low value. Similarly the time taken by the OLAP transaction for the scan increased linearly for the Regular GC, but it was almost constant for Interval GC.

[![OLAP Benchmark](https://user-images.githubusercontent.com/6085092/55759310-007e1c80-5a27-11e9-8533-dcef00676cb6.png)](https://docs.google.com/presentation/d/1JDZ1yZ2ZTGQx5yxqLpDENALZ1r4oMIinLFY99_hwFTw/edit#slide=id.g50f3bf8290_0_329)

We have to do more micro-benchmarks to compare against real world usage. 

## Future Work

As our stated 100% goal, we plan to do the multi threaded GC after this

## Glossary

- "Delta Record" = "Version" = "Undo Record" (`UndoRecord` in code)
- Regular GC = the earlier GC, which only collected from transactions older than the oldest active transaction.
- Interval GC = the GC that we implemented.
- Chain = The version chain (for each tuple)
- Head of the chain = The version pointed to by `version_ptr` from the table (for each tuple)



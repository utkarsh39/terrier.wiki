Instead of using a single thread to do both the serialization and the flushing-to-log-file, we now have two threads:
1. Serializer Thread (or Main Thread) : Which serializes the data and puts it into a buffer
2. Log Writer Thread : Which takes the serialized buffer and flushes it to disk

There are two buffer queues:
1. Empty Buffer Queue
2. Filled Buffer Queue

The Serializer Thread takes in a buffer from the Empty Buffer Queue and performs serialization and then pushes the buffer to the Filled Buffer Queue. The Log Writer Thread takes in a buffer from the Filled Buffer Queue and flushes it to disk, and then pushes the emptied buffer to the Empty Buffer Queue. 
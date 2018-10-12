## Steady State

Each stream within a QUIC connection will have a unique identifier for each stream associated with it. Byte ranges will select positions within each byte stream just like TCP.

### Connection Structure

* Streams will be partitioned into frames for placement into(UDP) packets.

**NOTE: Streams in QUIC provide a lightweight, ordered byte-stream abstraction.
There are two basic types of stream in QUIC. Unidirectional streams carry data in one direction: from the initiator of the stream to its peer; bidirectional streams allow for data to be sent in both directions.**

* Either type of stream can be created by either endpoint, can concurrently send data interleaved with other streams, and can be cancelled.
* As streams are partitioned into packets, a particular packet's payload should come from only a particular stream so that a single packet loss cannot impede progress of more than one stream.
 DOUBT: We know that streams --> divided into packets and
        packets -> into ip fragments having unique identifiers 
        to each fragment. 
        Does one stream means from one connection
        and what does a packet mean in a stream in terms of 
        above terminology








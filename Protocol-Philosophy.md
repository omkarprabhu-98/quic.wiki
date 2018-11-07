### Four Phases of the protocol to consider efficiency

**1)Startup**

The protocol aims to reduce latency during during connection establishment(aka as Startup phase) especially after resumption(beginning after a pause or interruption).

**2)Steady State**

Once steady state is attained the protocol aims to reduce latency and offer efficient performance to it's best even in the condition where the aggregate multitude of streams keep the channel occupied without exceeding congestion window size.

**3)Idle Entry**

Consider the scenario where the bandwidth is completely utilized and the buffer is full. The last packet that A wants to send to B is dropped and assume that no more packets are to be multiplexed after this moment. Then even though the channel is empty A has to wait for a timeout to re-transmit that last packet leading to latency.*This phenomenon is called the tail-drop in TCP*. The QUIC protocol aims to avoid this scenario.

**4)Idle Departure**

Periods of idleness on a stream may induce either end of the connection to discard some or all state, or induce some middlebox (e.g., NAT router) to discard state. QUIC accounts for each such loss of state, and provide efficient (low latency) methods for continuation.

### Index
* Startup
    * [Connecting Via Connection less UDP](https://github.com/omkarprabhu-98/quic/wiki/Connecting-Via-Connection-less-UDP)
    * [Connection Establishment and Resumption](https://github.com/omkarprabhu-98/quic/wiki/Connection-Establishment-and-Resumption)
* [Steady State](https://github.com/omkarprabhu-98/quic/wiki/Steady-State)







  




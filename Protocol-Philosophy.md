## Protocol Philosophy

### Four Phases of the protocol to consider efficiency

**1)Startup**

The protocol aims to reduce latency during during connection establishment(aka as Startup phase) especially after resumption(beginning after a pause or interruption).

**2)Steady State**

Once steady state is attained the protocol aims to reduce latency and offer efficient performance to it's best even in the condition where the aggregate multitude of streams keep the channel occupied without exceeding congestion window size.

**3)Idle Entry**

Consider the scenario where the bandwidth is completely utilized and the buffer is full. The last packet that A wants to send to B is dropped and assume that no more packets are to be multiplexed after this moment. Then even though the channel is empty A has to wait for a timeout to re-transmit that last packet leading to latency.*This phenomenon is called the tail-drop in TCP*. The QUIC protocol aims to avoid this scenario.

**4)Idle Departure**

### Connecting Via Connection less UDP(Overcoming NATs)

QUIC protocol runs over UDP. Hence, the most significant issue is how can the protocol assign sequence numbers to the packets under transit. In other words connection oriented approach should be incorporated by the protocol over UDP. 

#### Challenges faced 

*1) Assigning sequence numbers: *

*2) Presence of Middle Boxes such as NAT: *

In case of TCP if NAT wants to stop providing support for TCP connections then it can send a tear down connection request by TCP reset to both ends.

However, in the case of UDP as no connections are involved NAT port unbinding can take place without any specific notifications. So an additional packet send by the sender will  trigger a dynamic but different port number instantiated for the sender. This is problematic as QUIC relies on understanding traffic of the same connection between sender and receiver.  


*3) *




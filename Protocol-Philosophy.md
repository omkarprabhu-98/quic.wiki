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

**1) Identify unique connections in absence of connections:**

The protocol aims to use CID(Connection Identifier, its 64 bits) that is universally unique. The CID is usually present in the first UDP packet that signifies the start of the stream of packets for that connection and the same CID appears implicitly or explicitly in the successive packets in that connection. Hence, packets that belong to the same connection can be identified.

**2) Presence of Middle Boxes such as NAT:**

In case of TCP if NAT wants to stop providing support for TCP connections then it can send a tear down connection request by TCP reset to both ends.

However, in the case of UDP as no connections are involved NAT port unbinding can take place without any specific notifications. So an additional packet send by the sender will  trigger a dynamic but different port number instantiated for the sender. This is problematic as QUIC relies on understanding traffic of the same connection between sender and receiver for congestion control.

*From server's point of view:* If port unbinding takes place then it's unknowingly sending data to a black hole which never receives the sender. Moreover TCP GET request usually take 60 seconds on an average for response. So, NAT might be unbinding ports due to idleness which is undesired due to aforementioned problems.

Hence the protocol aims to use the UPnP(Plug and Play Protocol) to bypass the services of NAT.

Another remedy is to make the client send additional traffic to the existing NAT port binding so that NAT does not unbind the port. This is called as Proactive establishment of port binding and it is a very expensive procedure.

DOUBT: resetting table entry expiration time

**3)Monitoring effectiveness of the keep alives:**

*Step 1:*
The server sends a keep-alive probe after an algorithmically determined idleness period since the last client packet transmission.

*Step 2:*
The client will maintain a corresponding timer, and will be alerted when the time has expired and some additional time has passed(1 RTT or more).

*Step 3:*
The client will then ACK/NAK that probe packets arrival in step-1 to revitalize the NAT binding.

NAK: Indicates a message to shorten timeout interval in both sides

ACK: Indicates a message to potentially lengthen the timeout interval.


**Packet Fragmentation**

TCP has MSS(Maximum Segment Size) as part of the protocol to ensure that the segments from TL when encapsulated with headers of Link Layer and Network Layer do not exceed the MTU unit length.

However, UDP segments may exceed the MTU length and will be fragmented at the IP level.

*Key points to be noted during Fragmentation:*

1) The initial packet will hold the UDP source,target and the CID.

2)However the remaining packets will be devoid of such identification.

3)So, the IP layer will introduce an identification field at its own level which is usually 16 bits in length.

**NOTE:**(DOUBT: Why square root)

As the fragment numbers are 16 bits, there exists 2^16 unique fragment numbers to identify one connection. Hence, if window size of sender and receiver exceeds 256 there is possibility of collision of two or more packets from the **same** connection stream in the receiving end.

Even if window size is less than 256 there is possibility of collision of two or more packets from **different** connections as the NAT router may direct a collection of separate connections towards a single server IP address.

**Solution:**

1)Packets that are miss-assembled will be detected as garbled by an authentication hash.  **As a result, reassembly errors cannot cause protocol errors that are any worse than discarding the packets that might be fragmented.**








  




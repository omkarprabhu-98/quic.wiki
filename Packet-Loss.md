## Packet Loss

As a matter of fact packet losses in the internet on an average sums up to a value of 1-2% of all the packets. The statistics are covered by the experiments carried out by chrome and other browsers. 

**The main causes of packet losses are devoted to the following**
* Congestion in routers during switching operations.
* Output buffer sizes are exceeded.
* Analog factors of the transmission lines, but such losses are negligible.

**QUIC employs two mechanisms to deal with packet losses**
* Forward error correction by means of packet level error correcting codes.
* Lost data re transmissions which are considered costly in some scenarios.

For shorter streams, redundant information may be added by the protocol to facilitate error correction, and reduce the need for re-transmission.

Whereas for larger streams, where serialization latency(Serialization delay is the time it takes for a unit of data, such as a packet, to be serialized for transmission on a narrow serial channel such as a cable. Serialization delay is dependent on size, which means that longer packets experience longer delays over a given network path.) is dominant FEC(Forward Error Correction) redundancy will be eliminated for most packets of the stream.

### Congestion Avoidance

QUIC plans to handle packets losses analogues to the way TCP handles these losses. An addition that QUIC protocol proposes is to use the bandwidth estimator that estimates the available bandwidth of the channel. Then QUIC takes precaution to ensure that pacing packets do not exceed the bandwidth that is predicted by the bandwidth estimator. Hence, obtaining smoother range of bandwidth transmissions rates, and a much faster tracking of available bandwidth.

However QUIC uses NACK which is explicitly send by the receiver who detects the packet loss to the sender. In response, the transmitter of the packet should change its current rate of transmission. 

**This can be done by**
* Reducing Congestion windows.
* Adding additional wait times between paced transmissions of UDP packets.

**How does QUIC ensure fairness while still ensuring lesser packet losses?**

The adjustment made to the sender’s transmission rate will be similar to what is performed by TCP. The response should be roughly equivalent,to what would take place in TCP if all multiplexed streams were separate TCP connections, and one of those hypothetical TCP streams received a NACK.

**The goal of this similarity**
* Is to be “TCP Friendly”. 
* Not dominate flows (impeding TCP activity)
* Not relinquishing control (allowing TCP to dominate utilization).

### Attack Mitigation for Optimistic ACK Attacks

**Problem of DOS attacks**
A malformed or potentially malicious client consistently acknowledges packets, even including ones that were not truly received. QUIC protocol depends on the receiver to calculate the potential bandwidth and as a result DOS attack is possible by a single rougue client that misleads the server.

**Proposed solution by QUIC protocol**
The client should not be allowed to mislead the server by giving a proof to the server of it successfully receiving a packet.

**How does QUIC enforce the above?**
* **Probabilistic proof of receipt** Each packet will include approximately one bit of entropy. This is an unpredictable bit, which is present in the encrypted payload.Each QUIC ACK, will contain a commutative checksum .The checksum will be 8 bits in length, and will include the entropy from all the packets that the receiver asserts it has received.**If a server ever detects a mistaken checksum, it will presume that the cause is a malformed receiver, and will terminate the connection.**

### Plausible Error Correcting Patterns

Error correction in the face of packet loss should make use of the fact that a whole packet is lost or the whole packet arrives intact.

* Basic block-level error correcting scheme: is to send N packet payloads, and then send the parity (bit wise sum) of all the payloads.That scheme can be shown to support 1 packet loss error correcting. 

**Advantages of using such a simple parity scheme**
Scalable in terms of redundancy, as a small value of N implies high redundancy (additional bandwidth used), while a large value of N implies reduced redundancy.

* Using a parity system(similar to RAID 6): In this scheme, two parity packets are sent following N data packets, and it can correct for up to 2 packets lost in the N+2 packets transmitted, hence avoiding the need to re-transmit the lost packets. 

## Pacing To Reduce Packet Loss

QUIC congestion avoidance strategy is based on bandwidth estimation plus pacing. Packet losses can be reduced by controlling the pacing rate is such a way to ensure fairness with TCP protocol as mentioned earlier.

## Re-transmission Recovery From Packet Loss

QUIC models the TCP protocol for re-transmission of packets that cant be corrected using FEC or recovered(when error-recovery limits of the protocol) is by-passed. 
* Timeouts are used to instigate re-transmissions.
* ACK's will provide information to the sender regarding available bandwidth.

## Proactive Speculative Re-transmission

**Problem**
QUIC uses streams to prevent Head of Line Blocking. However, if the initial cryptographic negotiation packets before complete connection establishment phase is lost, then all streams would be blocked.

**Solution**
QUIC uses pro-active speculative re-transmissions to re-transmit these initial packets even before it receives an evidence of a packet loss. Hence, avoiding blocking. Even if the packet is not lost a duplicate ACK is ignored subsequently.

**Advantage**
FEC groups in QUIC are transmitted sequentially, while speculative packets can be out of order. This reduces the chance that any correlated packet loss will hamper more than one packet among a set of redundant packets.








 








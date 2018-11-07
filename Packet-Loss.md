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

## Congestion Avoidance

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









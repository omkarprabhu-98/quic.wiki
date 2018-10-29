## Motivations

Protocol to move request, responses and interactions through the internet with less latency and fewer retransmits. Pairs of IP addresses and sockets are finite - too many distinct connections are made between client and servers thereby using many sockets which might be redundant - DOUBT.

A multiplexed transport has a potential for:
* unifying traffic (maintaining lesser open connections) and reducing port utilization count
* allow higher level application protocols like [SPDY](https://www.chromium.org/spdy/spdy-whitepaper) to reduce or compress redundant data (SPDY uses header compression which helps in fewer packets thus saving bandwidth)
* DOUBT

2 primary motivations:
* better support SPDY
* further coalesce traffic

### SPDY support motivations
SPDY - multiplexed stream protocol currently over TCP with
* reduced latency -> send requests as soon as possible (don't wait for the previous GET to finish is possible)
* reduce bandwidth utilization -> compress out redundant traffic

#### Problems:
1. Single packet delay induces head of line blocking of the stream - TCP only provides a single serialized stream interface, a delay of only one packet causes the entire set of SPDY streams to pause
2. DOUBT
3. [TLS](https://hpbn.co/transport-layer-security-tls/) resumption delay - TLS handshake takes 1RTT additional before data transfer. This delay is due to the implementation of TCP and not required for additional security
4. TLS decryption dependency - Prior packets must be decrypted before later packets can be decrypted to order packets - DOUBT

## Goals 
1. Complete Deployment in today's internet (middle-boxes allowing packets used by this protocol and runs on client machines without kernel changes)
2. Reduced head-of-line blocking due to packet loss (Problem 1 for SPDY)
3. Low latency in round-trip times for
    1. connection setup/resumption - To establish 0RTT connection setup explained in later sections
    2. Perform Forward Error Correction (FEC) to reduce retransmission after packet corruption
4. Improved support for mobile, latency and efficiency (TCP connections are torn down on radio shutdowns, better connection resumption techniques may help here).
5. Congestion avoidance like TCP but for the single connection of multiplexed streams. Also, individual stream flow control to not overwhelm a slow sink at the receiver by a fast source at the sender.
6. Privacy assurances similar to TLS but without DOUBT Problem 4. The protocol should use encryptions/decryptions techniques.
7. Support for reliable and safe scaling of resource requirements like buffers, including buffer management to prevent DoS attacks.
8. Reduced bandwidth consumption and an increased channel status response (single signal of the status of the channel across the streams)
9. Try to reduce packet count as much as possible without it affecting other goals.
10. Reliable transfer for multiplexed streams.
11. DOUBT
12. Reuse or evolve existing protocols whenever possible, but it should affect the above goals.

### Justification and Some implications
* Goal 1: Middle-boxes and NAT's today will block any transport based formats other than TCP and UDP. Thus any other evolutionary protocol cannot be considered.
* Goal 2: Modification by evolving TCP to prevent head-of-line blocking are plausible but cannot be deployed widely until kernel changes take place. Any other significant modifications to TCP may cause the problem mentioned above and may take many years to evolve.
* Goal 3: Using error corrections for TCP may cause significant changes to it and thus again be slow to deploy worldwide.
* Goal 4: Using QUIC's 0RTT connection setup will greatly benefit users.
* Goal 5: QUIC should provide a TCP friendly and compatible protocol as TCP's congestion control is widely deployed. Improvements are expected in agility and notification because of multiple streams DOUBT should which should be adjusted based on overall losses to the multiplexed stream.
* Goal 6: DOUBT
* Goal 7,8,9,10: Doubt

### Why not use SCTP over DTLS?
[SCTP](https://tools.ietf.org/html/rfc4960) provides stream multiplexing. [DTLS]() provides SSL quality security over UDP

#### Problems
1. Connection Establishment of SCTP over DTLS: 

QUIC believes to have 0 RTT in connection re-establishment. SCTP and DTLS are layered and thus on top of each other and their connection latencies will hence add up. The [draft](https://tools.ietf.org/html/draft-tuexen-tsvwg-sctp-dtls-encaps-00) states that a STLS connection must be established before SCTP can be set up (as the cryptographic negotiations should be made before any data transfer for security of the channel packets).

* SCTP requires 1RTT prior to data transfer (section 5 in the RFC) 
* DTLS modelled after TLS (has [2 RTT HELLO exchange](https://hpbn.co/transport-layer-security-tls/)) has 3 RTT which compares to TLS (2 RTT HELLO) + TCP Connection RTT
Thus a total of 4 RTT required to establish SCTP over DTLS.

But we expect QUIC to perform a connection establishment of 0RTT overhead in best case (some factors are needed to be considered for this). Reduction of latency in SCTP + DTLS may be possible with major changes and merging the two protocols

2. Efficient Utilization of Bandwidth for SCTP over DTLS:

The layering of these two protocols makes it difficult to utilize bandwidth efficiently. SCTP converts data to packets and DTLS requires to transport, distinctive packet information in the form of cryptographic initialization vectors (arbitrary numbers that can be used along with a secret key for data encryption/decryption), used for decryption of packets. With QUIC, an integrated protocol it can utilize the sequencing information for the stream protocol to be used as a basis for initialization vector for packet decryption. Thus saving packet overhead and increasing packet efficiency.

3. Packet Loss Retransmission Latency:

Goal 3ii suggests FEC implementation to avoid/reduce retransmissions. Neither DTLS nor SCTP have provisions for it currently. There is some effort to add it beneath SCTP, so its possible but it would have complications of its own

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

Problems:
1. Single packet delay induces head of line blocking of the stream - TCP only provides a single serialized stream interface, a delay of only one packet causes the entire set of SPDY streams to pause
2. DOUBT
3. [TLS](https://hpbn.co/transport-layer-security-tls/) resumption delay - TLS handshake takes 1RTT additional before data transfer. This delay is due to the implementation of TCP and not required for additional security
4. TLS decryption dependency - Prior packets must be decrypted before later packets can be decrypted to order packets - DOUBT

## Goals 
1. Complete Deployment in today's internet (middle-boxes allowing packets used by this protocol and runs on client machines without kernel changes)
2. Reduced head-of-line blocking due to packet loss (Problem 1 for SPDY)
3. Low latency in round-trip times for
    1. connection setup/resumption - DOUBT
    2. Perform Forward Error Correction (FEC) to reduce retransmission after packet corruption
4. Improved support for mobile, latency and efficiency (TCP connections are torn down on radio shutdowns, better connection resumption techniques may help here).
5. Congestion avoidance like TCP but for the single connection of multiplexed streams. Also, individual stream flow control to not overwhelm a slow sink at the receiver by a fast source at the sender.
6. Privacy assurances similar to TLS but without DOUBT Problem 4. Protocol should be use encryptions/decryptions techniques.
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
* Goal 4: DOUBT
* Goal 5: QUIC should provide a TCP friendly and compatible protocol as TCP's congestion control is widely deployed. Improvements are expected in agility and notification because of multiple streams DOUBT should which should be adjusted based on overall losses to the multiplexed stream.
* Goal 6: DOUBT
* Goal 7,8,9,10: Doubt
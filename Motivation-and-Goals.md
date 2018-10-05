## Motivations

Protocol to move request, responses and interactions through the internet with less latency and fewer retransmits. Pairs of IP addresses and sockets are finite - too many distict connections are made between client and servers. 

A multiplexed transport has potential for:
* unifying traffic and reducing port utilization count
* allow higher level application protocols like [SPDY](https://www.chromium.org/spdy/spdy-whitepaper) to reduce or compress redundant data
* with layer-3 load balancers, it can allow the different data flows, coming and going to a client, to be served on a single server

2 primary motivations:
* better support SPDY
* further coalesce traffic

### SPDY support motivations
SPDY - multiplexed stream protocol currently over TCP with
* reduced latency -> send requests as soon as possible 
* reduce bandwidth utilization -> compress out redundant traffic

Problems:
1. Single packet delay induces head of line blocking of the stream - TCP only provides a single serialized stream interface, a delay of only one packet causes the entire set of SPDY streams to pause
2. DOUBT
3. [TLS](https://hpbn.co/transport-layer-security-tls/) resumption delay - TLS handshake takes 1RTT additional before data transfer. This delay is due to implementation of TCP and not required for additional security
4. TLS decryption dependency - Prior packets must be decrypted before later packets can be decrypted for in-ordering 

## Goals 
1. Deployment in today's internet (passes through middle-boxes and runs on client machine without kernel changes)
2. Reduced head-of-line blocking due to packet loss
3. Low latency in round trip times for connc


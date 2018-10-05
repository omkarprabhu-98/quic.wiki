## Quick UDP Internet Connections

Transport layer network protocol designed by Jim Roskind at Google, initially implemented in 2012. The protocol has now been deployed at scale across Google. QUIC is very similar to TCP+TLS+HTTP/2 implemented on UDP. 
Key features of QUIC over existing TCP+TLS+HTTP2 include: 
* Dramatically reduced connection establishment time
* Improved congestion control
* Multiplexing without head of line blocking
* Forward error correction
* Connection migration

References
* https://docs.google.com/document/d/1RNHkx_VvKWyWg6Lr8SZ-saqsQx7rFV-ev2jRF
UoVD34/edit
* https://www.chromium.org/quic
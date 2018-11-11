## Buffer Bloat 
Bufferbloat is a cause of high latency in packet-switched networks caused by excess buffering of packets. Bufferbloat can also cause packet delay variation (also known as jitter), as well as reduce the overall network throughput.

Some communications equipment manufacturers designed unnecessarily large buffers into some of their network products. In such equipment, bufferbloat occurs when a network link becomes congested, causing packets to become queued for long periods in these oversized buffers. In a first-in first-out queuing system, overly large buffers result in longer queues and higher latency, and do not improve network throughput.

### Local Buffer Control
One place where buffering is potentially controllable, and observable, is on a machine associated with a sender endpoint. The protocol is made aware of the local current queue size (to the extent the hardware and OS will allow), and works to minimize the actual size, subject to avoiding starvation of the local egress link for lack of efficiently buffered data.

### References
* Bufferbloat: Dark Buffers in the Internet, https://youtu.be/qbIozKVz73g
* https://www.bufferbloat.net/projects/bloat/wiki/Introduction/

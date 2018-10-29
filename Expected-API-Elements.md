This section summarizes various API elements that we hope to be present in QUIC

### API Concepts
1. Add new streams to a connection also separately reading and writing various streams independently
2. Access a stream
3. Specify characteristics
    * Reliability
    * Performance trade-offs (jitter via added redundancy vs bandwidth usage reduction with reduced redundancy)

#### Stream Characteristics
* Adjustable redundancy level (Trade bandwidth for saving latency)
* Adjustable Prioritization Levels - like SPDY DOUBT

Keep a out-of-band stream, always available for signaling state changes => Control channel

Reserved Stream for cryptographic negotiations

#### Insequence data delivery
TCP reliability + in-order delivery should be present. API for a stream which mimics TCP socket interfaces of SPDY + masking internal packet loss + data in each stream independent of transamission of another stream (basically no head of line blocking in the transport layer like TCP)

#### Connection Status 
Separation between application an actual connection eg. Application is finished sending it may try to close the connection but data may still be queued up locally in buffers cannot be discacrded. Thus this leads to Race condition or undefined behaviour.

QUIC should Better support connections and bindings with application layer -> application layer should be able to view these variables:
- RTT (current smoothed estimate)
- Packet size (overhead + payload)
- Bacndwidth (across entire connection)
- Congestion window size
- Peak sustained Bandwidth
- Queue size
- Bytes in queue
- Per stream queue sizez

Applicaition layer should receive notifications for 
- Queue size when dropped to 0
- All ACK for requests have been received
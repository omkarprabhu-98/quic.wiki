Each stream within a QUIC connection will have a unique identifier for each stream associated with it. Byte ranges will select positions within each byte stream just like TCP.

### Connection Structure

* Streams will be partitioned into frames for placement into(UDP) packets.

**NOTE: Streams in QUIC provide a lightweight, ordered byte-stream abstraction.
There are two basic types of stream in QUIC. Unidirectional streams carry data in one direction: from the initiator of the stream to its peer; bidirectional streams allow for data to be sent in both directions.**

* Either type of stream can be created by either endpoint, can concurrently send data interleaved with other streams, and can be cancelled.
* As streams are partitioned into packets, a particular packet's payload should come from only a particular stream so that a single packet loss cannot impede progress of more than one stream.

* When there is no sufficient data in a stream to fill a packet then frames from more than one stream can be packed into a single packet.
DOUBT:  Such packing should reduce the packet-count-overhead, and diminish serialization latency.

### SECURITY: TAMPER RESISTANCE, PRIVACY, AUTHENTICITY

* Packets will be protected with AEAD (Authenticated Encryption with Associated Data).
* Around 8 bytes of authentication overhead will be needed in each packet.
* Each packet needs some initialization vector (IV) bytes of nonce for use in encrypting. The nonce needs to be unique for every packet. The desirable algorithm is the one that allows nonce to be implemented easily using a simple counter. AEAD algorithm is chosen for this purpose.
 
* **DOUBT:** We should provide support to pad packets to reduce vulnerability to traffic analysis.

### ISOLATED-PACKET-ENCRYPTION

* In any isolated-packet-encryption mode, QUIC aims to not extend latency due to encryption beyond that which is mandated by a delayed packet.  
* For example, if decryption of a packet required either the plaintext or ciphertext of some other packet then we would not have an isolated-packet-encryption property.

### Index
* Packets losses And Buffer Bloat
    * [Connecting Via Connection less UDP](https://github.com/omkarprabhu-98/quic/wiki/Connecting-Via-Connection-less-UDP)
    * [Connection Establishment and Resumption](https://github.com/omkarprabhu-98/quic/wiki/Connection-Establishment-and-Resumption)
* [Steady State](https://github.com/omkarprabhu-98/quic/wiki/Steady-State)









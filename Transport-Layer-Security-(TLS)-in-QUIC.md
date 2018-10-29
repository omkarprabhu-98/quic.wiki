### TLS

Transport Layer Security (TLS) is a cryptographic protocol designed to provide communications security over a computer network. The TLS protocol aims primarily to provide privacy and data integrity between two or more communicating computer applications.

### TLS Handshake

* The client sends a "Client hello" message to the server, along with the client's random value and supported cipher suites.
* The server responds by sending a "Server hello" message to the client, along with the server's random value.
* The server sends its certificate to the client for authentication and may request a certificate from the client. The server sends the "Server hello done" message.
* If the server has requested a certificate from the client, the client sends it.
* The client creates a random Pre-Master Secret and encrypts it with the public key from the server's certificate, sending the encrypted Pre-Master Secret to the server.
* The server receives the Pre-Master Secret. The server and client each generate the Master Secret and session keys based on the Pre-Master Secret.
* The client sends "Change cipher spec" notification to server to indicate that the client will start using the new session keys for hashing and encrypting messages. Client also sends "Client finished" message.
* Server receives "Change cipher spec" and switches its record layer security state to symmetric encryption using the session keys. Server sends "Server finished" message to the client.
* Client and server can now exchange application data over the secured channel they have established. All messages sent from client to server and from server to client are encrypted using session key.

### TLS v1.2 vs TLS v1.3

![TLS 1.2](https://www.cloudflare.com/img/learn/tls/tls-1.2-vs-1.3-a.png)

![TLS 1.3](https://www.cloudflare.com/img/learn/tls/tls-1.2-vs-1.3-b.png)

### References

* https://tools.ietf.org/pdf/draft-ietf-quic-tls-13.pdf
* https://en.wikipedia.org/wiki/Transport_Layer_Security#TLS_handshake
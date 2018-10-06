For minimizing startup latency and to use the first contact also for data response, the very first packets sent over QUIC include session negotiation information along will one or more requests. QUIC is designed to guess or assume that the client has: 
* acceptable cryptographic credentials needed for at least the encryption of this request 
* connection credentials such that anti-[DDOS](https://insights.sei.cmu.edu/sei_blog/2016/11/distributed-denial-of-service-attacks-four-best-practices-for-prevention-and-response.html) challenge (SYN Cookies and RST Cookies given https://www.incapsula.com/ddos/attack-glossary/syn-flood.html)  is not needed which amounts to additional 1RTT
* DOUBT
If the server declines to accept credentials, additional negotiations which require RTT, thus making it similar to TCP connection establishment or [SSL HELLO](https://www.ibm.com/support/knowledgecenter/en/SSFKSJ_7.1.0/com.ibm.mq.doc/sy10660_.htm)

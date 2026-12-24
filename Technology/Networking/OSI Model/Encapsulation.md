**Encapsulation** is the process of each layer wrapping the **[[OSI Model#^d95b46|PDU]]** from the layer above with its own header. The wrapped PDU becomes the payload of the new PDU.[^wiki-encap]

When sending, the PDUs are built from the top layer down:

```
Data    = [HTTP request]
Segment = [TCP header | Data]
Packet  = [IP header  | TCP header | Data]
Frame   = [MAC header | IP header  | TCP header | Data]
```

The **[[PDU#Network Frame|Frame]]** is then sent across the network as **[[PDU#Bit|Bits]]** by the **[[Layers#1. Physical Layer|Physical Layer]]**.

![[Encapsulation Diagram]]

Each layer only reads its own header and treats everything inside it as payload. For example, a router reads the IP header of a **[[PDU#Packet|Packet]]** to decide where to send it[^rfc1812], but never reads the **[[PDU#Segment|Segment]]** or **[[PDU#Data|Data]]** inside it.

An example of **Encapsulation** in action is:

An email being sent:
```
Data    = [SMTP message]
Segment = [TCP header | Data]
Packet  = [IP header  | TCP header | Data]
Frame   = [MAC header | IP header  | TCP header | Data]
```

The email client creates the email using the SMTP **[[Layers#7. Application Layer|Application Layer]]** protocol. This is wrapped in a **[[PDU#Segment|Segment]]**, which adds the mail server's port (587[^rfc6409] or 465[^rfc8314] when an email client sends to its mail server, and 25 between mail servers[^rfc5321][^rfc6409]). The Segment is then wrapped in a **[[PDU#Packet|Packet]]**, which adds the mail server's IP address so routers can direct it across networks. Finally, the Packet is wrapped in a **[[PDU#Network Frame|Frame]]**, which adds the MAC address of the next device on the local network, usually the home router (see **[[Hop]]**).

## Decapsulation

On the receiving side the process runs in reverse. Each layer reads and removes its own header, then passes the payload up to the layer above, until the application receives the original **[[PDU#Data|Data]]**.[^wiki-encap]

---

## References

[^wiki-encap]: [Wikipedia: Encapsulation (networking)](https://en.wikipedia.org/wiki/Encapsulation_(networking)) — Encapsulation and Decapsulation
[^rfc1812]: [RFC 1812: Requirements for IP Version 4 Routers](https://www.rfc-editor.org/rfc/rfc1812#section-5.2.4.3) — routers choose where to send a Packet using its destination IP address
[^rfc6409]: [RFC 6409: Message Submission for Mail](https://www.rfc-editor.org/rfc/rfc6409#section-3.1) — mail clients submit on port 587, while relay between servers stays on port 25
[^rfc8314]: [RFC 8314: Cleartext Considered Obsolete](https://www.rfc-editor.org/rfc/rfc8314#section-3.3) — port 465 for submission over TLS
[^rfc5321]: [RFC 5321: Simple Mail Transfer Protocol](https://www.rfc-editor.org/rfc/rfc5321#section-4.5.4.2) — SMTP and port 25

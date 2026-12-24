## Bit
A **Bit** is the smallest unit of measurement of digital information in computing. It is a binary representation of data with its purpose being to facilitate interaction with hardware logic gates. In networking this is usually implemented via an electrical, optical or radio signal.
## Network Frame
A Network Frame (commonly referred to as a **Frame**) is the **[[OSI Model#^d95b46|PDU]]** that exists at the **[[Layers#2. Data Link Layer|Data Link Layer]]**. It consists of a single header with information on the:
- Source MAC Address
- Destination MAC Address[^wiki-eth]
As well as a payload consisting of a single **[[#Packet]]**

On a **[[Trunk]]**, a switch also inserts an 802.1Q VLAN tag into this header.[^cisco-dot1q]
## Packet
A **Packet** is the **[[OSI Model#^d95b46|PDU]]** that exists at the **[[Layers#3. Network Layer|Network Layer]]**. It consists of a single header with information on the:
- Source IP Address
- Destination IP Address[^rfc791]
As well as a payload consisting of a single **[[#Segment]]**
## Segment
A **Segment** is the **[[OSI Model#^d95b46|PDU]]** that exists at the **[[Layers#4. Transport Layer|Transport Layer]]**. It consists of a single header with information on the:
- Source Port
- Destination Port[^rfc9293]
As well as a payload consisting of a single chunk of **Data** from the **[[Layers#7. Application Layer|Application Layer]]**
## Data
**Data** is the **[[OSI Model#^d95b46|PDU]]** that exists at the **[[Layers#7. Application Layer|Application Layer]]** (as well as the **[[Layers#5. Session Layer|Session]]** and **[[Layers#6. Presentation Layer|Presentation]]** layers). It is the actual message an application wants to send, such as a web page request or an email.

Unlike the other **[[OSI Model#^d95b46|PDUs]]**, Data has no network header. Instead it consists of:
- Headers defined by the application protocol (such as HTTP, HTTPS, MQTT[^mqtt] or SMTP[^rfc5321])
- The message content itself

The lower layers never read inside Data. To them it is just a payload of bytes.

For example, a browser requesting a web page sends this as Data:
```
GET /index.html HTTP/1.1
Host: example.com
```
`GET /index.html` is the request and `Host` is an HTTP header.[^rfc9112] The browser and web server understand these, but the lower layers only see bytes. With HTTPS, these bytes are encrypted before they reach the **[[Layers#4. Transport Layer|Transport Layer]]**[^rfc9110][^mdn-https], so the lower layers can't read them at all.[^rfc9846]

The **[[Layers#4. Transport Layer|Transport Layer]]** splits Data into chunks and wraps each chunk in a **[[#Segment]]**.

---

## References

[^wiki-eth]: [Wikipedia: Ethernet frame](https://en.wikipedia.org/wiki/Ethernet_frame) — the Frame header holds the destination and source MAC addresses
[^cisco-dot1q]: [Cisco: Inter-Switch Link and IEEE 802.1Q Frame Format](https://www.cisco.com/c/en/us/support/docs/lan-switching/8021q/17056-741-4.html) — on a trunk, the trunking device inserts an 802.1Q tag into the original Ethernet Frame's header
[^rfc791]: [RFC 791: Internet Protocol](https://www.rfc-editor.org/rfc/rfc791#section-3.1) — the Packet header holds the source and destination IP addresses
[^rfc9293]: [RFC 9293: Transmission Control Protocol (TCP)](https://www.rfc-editor.org/rfc/rfc9293#section-3.1) — the Segment header holds the source and destination ports
[^mqtt]: [MQTT Version 5.0 (OASIS Standard)](https://docs.oasis-open.org/mqtt/mqtt/v5.0/mqtt-v5.0.html) — MQTT is an application protocol that runs over TCP/IP
[^rfc5321]: [RFC 5321: Simple Mail Transfer Protocol](https://www.rfc-editor.org/rfc/rfc5321#section-4.5.4.2) — SMTP
[^rfc9112]: [RFC 9112: HTTP/1.1](https://www.rfc-editor.org/rfc/rfc9112#section-3) — the request line and Host header in the HTTP example (§3, §3.2)
[^rfc9110]: [RFC 9110: HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110#section-4.2.2) — HTTPS is HTTP secured with TLS
[^mdn-https]: [MDN: HTTPS](https://developer.mozilla.org/en-US/docs/Glossary/HTTPS) — HTTPS uses TLS to encrypt all communication between client and server
[^rfc9846]: [RFC 9846: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc9846#section-1) — data sent over TLS is only visible to the two endpoints

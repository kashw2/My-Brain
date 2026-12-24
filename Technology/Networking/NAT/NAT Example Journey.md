![[NAT Example Journey Diagram]]

On the way out, the home router rewrites the source address and **[[Port]]**, and saves the pair in its **[[Translation Table]]**. On the way back, it uses that entry to rewrite the destination to the PC's address and Port.[^rfc3022]

The router finds the PC from the reply's destination **[[Port]]** (`62001`):[^rfc3022]
 - Reading the Port means NAT works with the TCP/UDP header (**[[Layers#4. Transport Layer|Transport Layer]]**), not just the IP header (see **[[#Headers NAT Changes]]**)[^rfc3022]
 - After rewriting the destination, the router finds the PC's MAC address with **[[ARP]]**, like it would for any other **[[PDU#Packet|Packet]]**

## Headers NAT Changes

NAT rewrites two headers inside the same **[[PDU#Packet|Packet]]**:[^rfc3022]

| Layer | Header | On the way out | On the way back |
|---|---|---|---|
| **[[Layers#3. Network Layer\|Network]]** (L3) | IP | Source IP address and the IP checksum | Destination IP address and the IP checksum |
| **[[Layers#4. Transport Layer\|Transport]]** (L4) | TCP/UDP | Source Port and the TCP/UDP checksum | Destination Port and the TCP/UDP checksum |

The TCP/UDP checksum also covers the IP addresses, so it has to be recalculated even when only the IP address changes. That's why **[[Static NAT]]** still changes the TCP/UDP header, even though it leaves the Ports alone.[^rfc3022] Ping has no Port, so NAPT rewrites its ICMP query identifier instead.[^rfc3022]

The **[[PDU#Network Frame|Frame]]** (L2) is replaced at every **[[Hop]]** by every router, so that part isn't NAT.

---

## References

[^rfc3022]: [RFC 3022: Traditional IP Network Address Translator](https://www.rfc-editor.org/rfc/rfc3022#section-2.2) — NAPT maps a public address and Port to a private address and Port, the router rewrites the source address and Port on the way out and the destination address and Port on the way back, and ICMP query identifiers are rewritten in place of Ports (§2.2), the pair is saved when the first Packet goes out (§3.1), and the IP and TCP/UDP headers and checksums are rewritten, with the TCP/UDP checksum covering the IP addresses (§4.1)

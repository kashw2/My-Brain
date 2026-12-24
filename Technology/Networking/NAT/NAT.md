Network Address Translation
## Purpose

**NAT** was created to conserve IPv4 addresses, which were running out.[^rfc1631] Instead of every device needing its own **[[Public Address]]**, devices use **[[Private Address|Private Addresses]]** that are reused in other networks, and the **[[Router]]** at the edge swaps them for a Public Address as traffic crosses it.[^rfc1631]

This is how every device in a home shares the single Public Address the ISP gives the home router.[^rfc3022]

### Terminology
 - **[[#NAT (Network Address Translation)|NAT]]**: A **[[Router]]** rewriting the IP addresses in a **[[PDU#Packet|Packet]]** as it passes from one network to another[^rfc2663]
 - **[[Private Address]]**: An address that only means something inside one local network, such as `192.168.1.38`
 - **[[Public Address]]**: An address that is unique across the whole internet[^rfc1918]
 - **[[Port]]**: A number in the TCP or UDP header that identifies which application a connection belongs to
 - **[[Translation Table]]**: The router's record of which inside device each translated connection belongs to
 - **[[Static NAT]]**: NAT that maps one Private Address to one Public Address with a fixed rule, with no Ports
 - **[[NAPT (Network Address Port Translation)|NAPT]]**: NAT that also rewrites Ports, so many devices can share one Public Address
 - **[[Port Forwarding]]**: A fixed rule that sends traffic arriving on a public Port to one device inside

---

- [[Static NAT]]
- [[Translation Table]]
- [[NAT Example Journey]]

---

## References

[^rfc1631]: [RFC 1631: The IP Network Address Translator (NAT)](https://www.rfc-editor.org/rfc/rfc1631) — the original NAT proposal: a short-term solution to IP address depletion, where addresses inside a network aren't globally unique and are reused in other networks, and the NAT at the border pairs them with globally unique addresses (Abstract)
[^rfc3022]: [RFC 3022: Traditional IP Network Address Translator](https://www.rfc-editor.org/rfc/rfc3022#section-2.2) — NAT lets many home devices share the single address the provider assigns to their router (§1)
[^rfc2663]: [RFC 2663: NAT Terminology and Considerations](https://www.rfc-editor.org/rfc/rfc2663#section-3) — NAT maps IP addresses from one network to another
[^rfc1918]: [RFC 1918: Address Allocation for Private Internets](https://www.rfc-editor.org/rfc/rfc1918#section-3) — globally unique addresses (§3)

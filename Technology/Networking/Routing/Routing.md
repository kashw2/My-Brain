## Purpose

**Routing** is how a **[[PDU#Packet|Packet]]** gets from its source to a destination on a different network. It happens at the **[[Layers#3. Network Layer|Network Layer]]** and is carried out by **[[Router|Routers]]**.

No single router knows the whole path. Each router only picks the next **[[Hop]]** that gets the Packet closer, and this repeats until the Packet reaches the destination's network.

### Terminology
 - **[[Router]]**: A device that connects networks and forwards Packets between them using IP addresses
 - **[[Hop]]**: One step of the journey, from one device to the next
 - **[[Routing Table]]**: The list a Router checks to decide where to send each Packet
 - **[[Prefix]]**: A range of IP addresses, written like `31.91.0.0/16`
 - **[[Routing Table#Default Route|Default Route]]**: The route used when nothing more specific matches, written `0.0.0.0/0`
 - **[[Example Journey#NAT (Network Address Translation)|NAT]]**: Rewriting a Packet's IP addresses as it passes between networks, such as swapping a private address for a public one[^rfc2663]

---

- [[Router]]
- [[Hop]]
- [[ARP]]
- [[Example Journey]]
- [[Routing vs Forwarding]]
- [[Routing Table]]
- [[Route Aggregation]]
- [[Routing Protocols]]

---

## References

[^rfc2663]: [RFC 2663: NAT Terminology and Considerations](https://www.rfc-editor.org/rfc/rfc2663#section-3) — NAT maps IP addresses from one network to another

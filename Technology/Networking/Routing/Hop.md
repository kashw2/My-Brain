A **Hop** is one step of the journey between two devices on the same local network, such as a PC to its home router, or one router to the next.

Two layers work together at every hop:

|                         | Layer 2 (Data Link)               | Layer 3 (Network)                                     |
| ----------------------- | --------------------------------- | ----------------------------------------------------- |
| Address used            | MAC address                       | IP address                                            |
| Scope                   | One hop, within one local network | End to end, across many networks                      |
| Read by                 | Switches                          | Routers                                               |
| Changes at each router? | Yes, a new Frame every hop        | No, the destination stays the same for the whole trip |

Switches forward Frames using MAC addresses,[^wiki-switch] while routers forward Packets using IP addresses.[^wiki-router]

At each router the **[[PDU#Network Frame|Frame]]** is removed, the IP address is read, and the Packet is wrapped in a new Frame addressed to the next device.[^rfc1812] The new Frame has new MAC addresses: the source is the router's own MAC address, and the destination is the next device's MAC address, found with **[[ARP]]**.[^rfc1812] The **[[Layers#2. Data Link Layer|Data Link Layer]]** only ever delivers a Frame across one hop, while the **[[Layers#3. Network Layer|Network Layer]]** gets the Packet to its final destination.

---

## References

[^wiki-switch]: [Wikipedia: Network switch](https://en.wikipedia.org/wiki/Network_switch) — switches forward Frames using MAC addresses at Layer 2
[^wiki-router]: [Wikipedia: Router (computing)](https://en.wikipedia.org/wiki/Router_(computing)) — routers are Layer 3 devices that forward Packets hop by hop using their routing tables
[^rfc1812]: [RFC 1812: Requirements for IP Version 4 Routers](https://www.rfc-editor.org/rfc/rfc1812#section-1) — routers replace the Frame at every hop (§1, §5.2.1.2), the new Frame is addressed to the next hop's Link Layer address (§5.2.1.2) and its source is the sending router's own (§3.2)

## Terminology
 - **[[#Switch]]**: A device that connects devices on the same local network and forwards **[[OSI Model#Network Frame|Frames]]** between them using MAC addresses[^wiki-switch]
 - **[[#MAC Address]]**: A 48-bit address that identifies a network interface, written as six pairs of hexadecimal digits such as `AA:AA:AA:AA:AA:AA`[^wiki-mac]
 - **[[#MAC Address Table]]**: The switch's list of which port each MAC address is reachable through[^wiki-bridge]
 - **[[#Flooding]]**: Sending a Frame out of every port except the one it arrived on[^wiki-bridge]
 - **[[#Broadcast]]**: A Frame addressed to every device on the local network, with the destination MAC address `FF:FF:FF:FF:FF:FF`[^ciscopress-mac-address]
 - **[[#VLAN]]**: A separate local network created on a switch, isolated from the others at **[[OSI Model#2. Data Link Layer|Layer 2]]**[^wiki-vlan]
 - **[[#Trunk]]**: A single link that carries Frames for several VLANs, with each Frame tagged with its VLAN (802.1Q)[^wiki-vlan][^wiki-dot1q]
 - **[[#Spanning Tree]]**: A protocol that blocks redundant links between switches so Frames can't loop[^wiki-stp]
 - **[[#EtherChannel]]**: Several physical links between two devices grouped into one logical link[^wiki-etherchannel]

---

## MAC Address Table

A **[[#Switch]]** keeps a **MAC Address Table** that records which port each MAC address is reachable through.[^wiki-bridge]

| MAC Address         | Port | Device               |
| ------------------- | ---- | -------------------- |
| `AA:AA:AA:AA:AA:AA` | 1    | PC                   |
| `CC:CC:CC:CC:CC:CC` | 2    | Printer              |
| `EE:EE:EE:EE:EE:EE` | 3    | Home router          |
| `22:22:22:22:22:22` | 4    | Laptop, via Switch 2 |
| `44:44:44:44:44:44` | 4    | Server, via Switch 2 |

The mapping isn't 1:1, it's many-to-one. One port can have many MAC addresses, which is common when the port connects to another switch, but each MAC address is only on one port.[^ciscopress-mac-table] In the table above, port 4 connects to Switch 2, so both devices on Switch 2 are reachable through port 4.

When a **[[OSI Model#Network Frame|Frame]]** arrives, the switch looks up its destination MAC address in the table:
- **Found:** the Frame goes out of that port only.[^ciscopress-mac-table]
- **Not found:** the switch **[[#Flooding|floods]]** it.[^ciscopress-mac-table] Each device that gets a copy discards it unless the destination MAC address is its own.[^ciscopress-mac-address]

![[MAC Address Table Lookup]]

---

## Flooding

**Flooding** is sending a **[[OSI Model#Network Frame|Frame]]** out of every port except the one it arrived on.[^wiki-bridge]

A switch floods when the destination MAC address isn't in its **[[#MAC Address Table]]**, so it doesn't know which port leads to the device. Sending a copy out of every port means the Frame still reaches the device, wherever it is.[^ciscopress-mac-table][^wiki-bridge] When that device replies, the switch learns its port, so later Frames to it go out of that one port only.[^wiki-bridge]

---

## Broadcast

A **Broadcast** is a **[[OSI Model#Network Frame|Frame]]** addressed to every device on the local network. Its destination **[[#MAC Address]]** is `FF:FF:FF:FF:FF:FF`, which is all 48 bits set to `1`.[^ciscopress-mac-address]

- **The switch always [[#Flooding|floods]] it** out of every port except the one it arrived on.[^ciscopress-mac-address]
- **Every device accepts it.** A device keeps a Frame addressed to its own MAC address or to the broadcast address, and ignores the rest.[^wiki-broadcast-domain] So a Broadcast is read by every device, not just one.[^ciscopress-mac-address]

A Broadcast reaches every device in its **[[#VLAN]]** and stops there. Routers don't forward it, and each VLAN is separate. The area a Broadcast can reach is called a **broadcast domain**.[^ciscopress-mac-address][^wiki-broadcast-domain]

### What a Device Does With One

A Broadcast is the sender looking for someone, like asking a question out loud to a room. Each device that gets one:
1. Accepts it, because it's addressed to the broadcast address.[^wiki-broadcast-domain]
2. Unwraps the Frame and passes the contents up to the protocol they're for, such as **[[Routing#ARP|ARP]]**.[^ciscopress-mac-address]
3. Checks whether the message is about itself. Almost every device finds it isn't, and drops it.

#### Example: ARP Request

The PC (`192.168.1.38`) wants to send a Frame to the Home router (`192.168.1.1`), but doesn't know the router's MAC address yet. So it sends an **[[Routing#ARP|ARP]]** request as a Broadcast, asking "Who has `192.168.1.1`?".[^ciscopress-mac-address][^rfc826]

| Device      | IP address     | Is it `192.168.1.1`? | What it does                                          |
| ----------- | -------------- | -------------------- | ----------------------------------------------------- |
| Printer     | `192.168.1.20` | No                   | Drops it                                              |
| Laptop      | `192.168.1.42` | No                   | Drops it                                              |
| Home router | `192.168.1.1`  | Yes                  | Replies straight to the PC with `EE:EE:EE:EE:EE:EE` |

The router is the only one that replies.[^rfc826] If the Printer or Laptop already had the PC in its ARP table, it would update that entry with the PC's MAC address, but it wouldn't add a new one.[^rfc826]

Ignoring a Broadcast still takes work, because every device has to read it first.[^ciscopress-mac-address] In a **[[#Spanning Tree|loop]]**, the copies keep circling and pile up into a **broadcast storm**, which can use up so much of the network that normal traffic can't get through.[^wiki-broadcast-storm]

---

## Trunk

A **Trunk** is one link, usually between two **[[#Switch|switches]]**, that carries **[[OSI Model#Network Frame|Frames]]** for several **[[#VLAN|VLANs]]**.[^cisco-dot1q][^wiki-vlan] Without one, the switches would need a separate cable for each VLAN.[^wiki-vlan]

A Frame has no field saying which VLAN it belongs to, so the sending switch inserts an **802.1Q** tag holding the VLAN number. The switch at the other end reads the tag, removes it, and only forwards the Frame to ports in that VLAN.[^cisco-dot1q][^wiki-vlan] End devices never see the tag.[^cisco-dot1q]

The tag is 4 bytes, inserted into the **[[OSI Model#Network Frame|Frame's header]]** after the source MAC address. Because the Frame changes, the FCS is recalculated.[^cisco-dot1q]

| Destination MAC | Source MAC | **802.1Q tag (4 bytes)** | Type/Length | Data | FCS |
| --------------- | ---------- | ------------------------ | ----------- | ---- | --- |

### Example

![[Trunk Example|692]]

The PC and Laptop are both in VLAN 10, on different switches. When the PC sends the Laptop a Frame:
1. Switch 1 adds a VLAN 10 tag and sends the Frame across the Trunk.[^cisco-dot1q]
2. Switch 2 removes the tag and sends the Frame to the Laptop. The Server, in VLAN 20, never gets a copy.[^cisco-dot1q][^wiki-vlan]

### Native VLAN

The **Native VLAN** is the one VLAN whose Frames cross a Trunk without an 802.1Q tag. Frames from every other VLAN are tagged.[^cisco-dot1q] When a switch receives a Frame on a Trunk with no tag, it treats the Frame as part of the native VLAN.[^wiki-dot1q] Both ends of a Trunk must be set to the same native VLAN.[^cisco-dot1q]

![[Native VLAN Example|692]]

---

## Spanning Tree

Spanning Tree Protocol prevents **[[OSI Model#Network Frame|Frames]]** from being forwarded in a circle between **[[#Switch|switches]]**.[^wiki-stp] This can happen whenever there's more than one path between switches, such as two switches connected by two links. When the first switch **[[#Flooding|floods]]** a Frame (a **[[#Broadcast|broadcast]]**, or a destination **[[#MAC Address]]** not in its **[[#MAC Address Table]]**), it goes out both links. The second switch floods each copy too, including back out the other link, so the Frame returns to the first switch, which floods it again, and the loop never ends.

---
## References

[^wiki-switch]: [Wikipedia: Network switch](https://en.wikipedia.org/wiki/Network_switch) — a switch connects devices on a network, works at Layer 2, and learns the MAC addresses of connected devices so it only forwards data to the port of the destination device
[^wiki-mac]: [Wikipedia: MAC address](https://en.wikipedia.org/wiki/MAC_address) — MAC addresses are 48 bits, identify a network interface, and are written as six groups of two hexadecimal digits
[^wiki-bridge]: [Wikipedia: Bridging (networking)](https://en.wikipedia.org/wiki/Bridging_(networking)#Transparent_bridging) — the table records which port each address is reachable through, an unknown destination is flooded to every port except the one it came in on, the destination device gets the flooded Frame and replies, and that reply creates its entry so later Frames go out of one port only
[^wiki-vlan]: [Wikipedia: VLAN](https://en.wikipedia.org/wiki/VLAN) — a VLAN is a broadcast domain partitioned and isolated at Layer 2, separating ports into VLANs separates their traffic as if each group had its own switch, switches don't pass traffic between VLANs, VLAN tagging lets a single trunk carry data for multiple VLANs while without tagging each VLAN runs over its own cable, and trunks are often switch-to-switch links rather than links to hosts
[^wiki-dot1q]: [Wikipedia: IEEE 802.1Q](https://en.wikipedia.org/wiki/IEEE_802.1Q) — 802.1Q adds a tag to each Frame to show which VLAN it belongs to, and a Frame without a VLAN tag is assumed to be on the native VLAN
[^wiki-stp]: [Wikipedia: Spanning Tree Protocol](https://en.wikipedia.org/wiki/Spanning_Tree_Protocol) — STP blocks ports on redundant links between switches to build a loop-free topology
[^wiki-etherchannel]: [Wikipedia: EtherChannel](https://en.wikipedia.org/wiki/EtherChannel) — EtherChannel groups several physical Ethernet links into one logical link
[^ciscopress-mac-table]: [Cisco Press: The MAC Address Table (7.3)](https://www.ciscopress.com/articles/article.asp?p=3089352&seqNum=6) — one port can have many MAC addresses, which is common when it connects to another switch (7.3.4), and a MAC address that turns up on a different port has its entry replaced, so each MAC address is only on one port, and a Frame whose destination MAC address is in the table goes out that port only, while one that isn't goes out every port except the one it came in on (7.3.2)
[^ciscopress-mac-address]: [Cisco Press: Ethernet MAC Address (7.2)](https://www.ciscopress.com/articles/article.asp?p=3089352&seqNum=5) — a device discards a Frame whose destination MAC address doesn't match its own (7.2.3), and a broadcast Frame has the destination MAC address FF-FF-FF-FF-FF-FF (48 1s), is received and processed by every device, is flooded out every switch port except the incoming one, is not forwarded by a router, and is how ARP requests are sent (7.2.5)
[^cisco-dot1q]: [Cisco: Inter-Switch Link and IEEE 802.1Q Frame Format](https://www.cisco.com/c/en/us/support/docs/lan-switching/8021q/17056-741-4.html) — a trunk carries traffic for multiple VLANs over the same link, a device knows which VLAN traffic belongs to from its VLAN tag, the trunking device inserts the tag into the original Frame before sending it over the trunk, the receiving end removes the tag and forwards the Frame to its VLAN, 802.1Q is the IEEE standard for tagging Frames on a trunk, the tag is 4 bytes inserted in the original Ethernet header between the source address and Type/Length fields, because the Frame changes the trunking device recalculates the FCS, 802.1Q doesn't tag Frames on the native VLAN but tags all others, and both ends of a trunk must be set to the same native VLAN
[^wiki-broadcast-domain]: [Wikipedia: Broadcast domain](https://en.wikipedia.org/wiki/Broadcast_domain) — each node ignores any Frame not addressed to its own MAC address or the broadcast address, routers form the boundaries between broadcast domains, and a VLAN defines a broadcast domain
[^rfc826]: [RFC 826: An Ethernet Address Resolution Protocol](https://www.rfc-editor.org/rfc/rfc826) — an ARP request is broadcast to find the hardware (MAC) address for a protocol (IP) address, only the station that is the target protocol address adds the sender to its table and sends a reply to the sender, and a station that already has an entry for the sender replaces the old hardware address with the new one
[^wiki-broadcast-storm]: [Wikipedia: Broadcast storm](https://en.wikipedia.org/wiki/Broadcast_storm) — a broadcast storm is an accumulation of broadcast traffic that can use so much of the network it can no longer carry normal traffic, most commonly caused by a switching loop, where switches repeatedly rebroadcast broadcasts because a Frame has no TTL

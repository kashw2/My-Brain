## Terminology
 - **[[#Switch]]**: A device that connects devices on the same local network and forwards **[[OSI Model#Network Frame|Frames]]** between them using MAC addresses[^wiki-switch]
 - **[[#MAC Address]]**: A 48-bit address that identifies a network interface, written as six pairs of hexadecimal digits such as `AA:AA:AA:AA:AA:AA`[^wiki-mac]
 - **[[#MAC Address Table]]**: The switch's list of which port each MAC address is reachable through[^wiki-bridge]
 - **[[#Flooding]]**: Sending a Frame out of every port except the one it arrived on[^wiki-bridge]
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

![[MAC Address Table Lookup|692]]

---

## Flooding

**Flooding** is sending a **[[OSI Model#Network Frame|Frame]]** out of every port except the one it arrived on.[^wiki-bridge]

A switch floods when the destination MAC address isn't in its **[[#MAC Address Table]]**, so it doesn't know which port leads to the device. Sending a copy out of every port means the Frame still reaches the device, wherever it is.[^ciscopress-mac-table][^wiki-bridge] When that device replies, the switch learns its port, so later Frames to it go out of that one port only.[^wiki-bridge]

---

## Trunk

A **Trunk** is one link, usually between two **[[#Switch|switches]]**, that carries **[[OSI Model#Network Frame|Frames]]** for several **[[#VLAN|VLANs]]** at once.[^cisco-dot1q][^wiki-vlan] The switch sending a Frame across it adds a tag with the Frame's VLAN number, so the switch at the other end knows which VLAN the Frame belongs to.[^cisco-dot1q]

VLANs split one switch into separate networks: a Frame from a VLAN 10 port only goes to other VLAN 10 ports.[^wiki-vlan]

### Example

![[Trunk Example|692]]

Switch 1 and Switch 2 each have a device in VLAN 10 and one in VLAN 20:

| Device  | Switch   | VLAN |
| ------- | -------- | ---- |
| PC      | Switch 1 | 10   |
| Printer | Switch 1 | 20   |
| Laptop  | Switch 2 | 10   |
| Server  | Switch 2 | 20   |

The switches are connected by one cable, plugged into port 4 on Switch 1, so both VLANs have to cross that cable. A Frame on its own has no field that says which VLAN it's in, so Switch 2 couldn't tell a VLAN 10 Frame from a VLAN 20 one.[^cisco-dot1q] Without a Trunk, the switches would need one cable per VLAN: 2 VLANs would need 2 cables, and 50 VLANs would need 50.[^wiki-vlan]

When the PC sends a Frame to the Laptop:
1. The PC sends a normal Frame into Switch 1 on a VLAN 10 port.
2. Switch 1 inserts a tag saying VLAN 10 into the Frame, recalculates the FCS, and sends the Frame across the Trunk on port 4.[^cisco-dot1q]
3. Switch 2 reads the tag, removes it, and sends the Frame to the Laptop.[^cisco-dot1q] If it has to **[[#Flooding|flood]]**, it floods to VLAN 10 ports only, so the Server never gets a copy.[^wiki-vlan]

The PC and Laptop never see the tag, because only the switches add and remove it.[^cisco-dot1q] The tag's format comes from the **802.1Q** standard.[^cisco-dot1q]

The tag is 4 bytes inserted into the **[[OSI Model#Network Frame|Frame's existing header]]**, between the source MAC address and the Type/Length field:[^cisco-dot1q]

| Destination MAC | Source MAC | **802.1Q tag (4 bytes)** | Type/Length | Data | FCS |
| --------------- | ---------- | ------------------------ | ----------- | ---- | --- |

Inserting the tag changes the Frame, so Switch 1 recalculates the FCS before sending it, and Switch 2 removes the tag at the other end.[^cisco-dot1q]

### Native VLAN

The **Native VLAN** is the one VLAN whose Frames cross a Trunk without an 802.1Q tag. Frames from every other VLAN are tagged.[^cisco-dot1q] When a switch receives a Frame on a Trunk with no tag, it treats the Frame as part of the native VLAN.[^wiki-dot1q] Both ends of a Trunk must be set to the same native VLAN.[^cisco-dot1q]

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
[^ciscopress-mac-address]: [Cisco Press: Ethernet MAC Address (7.2)](https://www.ciscopress.com/articles/article.asp?p=3089352&seqNum=5) — a device discards a Frame whose destination MAC address doesn't match its own (7.2.3)
[^cisco-dot1q]: [Cisco: Inter-Switch Link and IEEE 802.1Q Frame Format](https://www.cisco.com/c/en/us/support/docs/lan-switching/8021q/17056-741-4.html) — a trunk carries traffic for multiple VLANs over the same link, a device knows which VLAN traffic belongs to from its VLAN tag, the trunking device inserts the tag into the original Frame before sending it over the trunk, the receiving end removes the tag and forwards the Frame to its VLAN, 802.1Q is the IEEE standard for tagging Frames on a trunk, the tag is 4 bytes inserted in the original Ethernet header between the source address and Type/Length fields, because the Frame changes the trunking device recalculates the FCS, 802.1Q doesn't tag Frames on the native VLAN but tags all others, and both ends of a trunk must be set to the same native VLAN
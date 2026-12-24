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

A switch only floods out of ports in the **Forwarding** state (see **[[#Port States]]**). A port in Discarding or Learning doesn't forward Frames, so it gets no copy, not even of a **[[#Broadcast]]**.[^wiki-stp]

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

![[Routing#ARP Request Example]]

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

![[Spanning Tree Example|692]]

### Root Bridge

The **Root Bridge** is the switch at the centre of the tree. Every other switch works out its best path to it.[^wiki-stp] The switch with the lowest **Bridge ID** becomes the Root Bridge.[^wiki-stp]

A Bridge ID has two parts, compared in this order:[^wiki-stp]
1. **Priority:** a number you can set. The default is `32768`, and it can only be set in multiples of `4096`.[^wiki-stp][^cisco-stp-config]
2. **MAC Address:** the switch's own **[[#MAC Address]]**. It's only compared if the priorities tie.[^wiki-stp]

Rapid PVST+ runs a separate Spanning Tree for each **[[#VLAN]]**, so each VLAN elects its own Root Bridge.[^cisco-stp-config] To tell them apart, part of the priority field holds the VLAN ID (the **extended system ID**).[^cisco-stp-config] So a switch with the default priority shows `32768 + 10 = 32778` on VLAN 10.

#### Election

Switches send each other **BPDUs** (Bridge Protocol Data Units) every 2 seconds. Each BPDU carries the Bridge ID of the switch the sender thinks is the Root Bridge.[^wiki-stp][^cisco-stp-config]
1. When the switches power up, each one acts as the Root Bridge.[^cisco-stp-config]
2. When a switch receives a BPDU naming a lower Bridge ID, it keeps that better information and stops claiming to be root.[^cisco-stp-config]
3. Its own BPDUs then name the new root, so the lowest Bridge ID spreads from switch to switch until they all agree.

| Switch | Priority | MAC Address         |
| ------ | -------- | ------------------- |
| SW1    | 32768    | `00:1A:00:00:00:03` |
| SW2    | 32768    | `00:1A:00:00:00:01` |
| SW3    | 32768    | `00:1A:00:00:00:02` |

The priorities tie, so the lowest MAC Address decides it: **SW2 becomes the Root Bridge**.[^wiki-stp]

#### Primary and Secondary

With the defaults, the Root Bridge is whichever switch has the lowest MAC Address, so admins choose the root themselves by lowering its priority:[^wiki-stp]
- `spanning-tree vlan 10 root primary` sets the switch's priority for VLAN 10 to `24576`[^cisco-stp-config]
- `spanning-tree vlan 10 root secondary` sets it to `28672`[^cisco-stp-config]

`28672` is still lower than the default `32768`, so if the primary fails, the secondary has the next lowest Bridge ID and becomes the Root Bridge.[^wiki-stp][^cisco-stp-config]

### Root Port

A **Root Port** is the one port on a non-root **[[#Switch]]** with the best path to the **[[#Root Bridge]]**. Every switch except the root bridge has exactly one, and the root bridge has none.[^wiki-stp][^cisco-rstp]

"Best" means the lowest **root path cost**. Each link has a cost, and a switch adds the cost of its own link to the cost its neighbour reports, so the root path cost is the total along the way to the root.[^wiki-stp] Faster links cost less:[^wiki-stp]

| Speed    | Cost |
| -------- | ---- |
| 10 Mbps  | 100  |
| 100 Mbps | 19   |
| 1 Gbps   | 4    |
| 10 Gbps  | 2    |

If two ports tie on cost, the switch picks the port whose neighbour has the lower Bridge ID. If that ties too, because both links go to the same neighbour, it picks the one connected to the neighbour's lower port ID.[^wiki-stp]

### Designated Port

Each link has one **Designated Port**: the end that can send the best path to the root onto that link, which is the end with the lowest root path cost. It forwards **[[OSI Model#Network Frame|Frames]]** onto the link.[^cisco-rstp][^wiki-stp] If both ends tie on cost, the switch with the lower Bridge ID wins.[^wiki-stp]

On a link from the root bridge, the root's end is the Designated Port, because its root path cost is 0 and no other port can beat it.[^wiki-stp][^cisco-rstp]

### Alternate Port

A port that is neither a Root Port nor a Designated Port becomes an **Alternate Port**. It's blocked: it doesn't forward Frames or learn MAC addresses.[^cisco-rstp][^wiki-stp] It still receives BPDUs, and it's a backup path to the root bridge, so it can take over if the Root Port fails.[^cisco-rstp][^wiki-stp]

Only one end of a blocked link is blocked. The other end is still a Designated Port, and one blocked end is enough to break the loop.[^wiki-stp]

### Port Role Example

Three switches are connected in a triangle. All three links are 1 Gbps (cost 4). SW1 has the lowest Bridge ID, and SW2's Bridge ID is lower than SW3's.

| Link    | SW1 end    | SW2 end    | SW3 end                 |
| ------- | ---------- | ---------- | ----------------------- |
| SW1–SW2 | Designated | Root Port  |                         |
| SW1–SW3 | Designated |            | Root Port               |
| SW2–SW3 |            | Designated | **Alternate (blocked)** |

1. **SW1 is the root bridge**, because it has the lowest Bridge ID.
2. **Root Ports:** SW2 and SW3 each reach SW1 directly for a cost of 4, so on each, the port facing SW1 is the Root Port.
3. **SW1's ends are Designated Ports**, because the root's cost is 0.
4. **The SW2–SW3 link:** both ends have a root path cost of 4, so they tie. SW2 has the lower Bridge ID, so its end is the Designated Port.
5. **SW3's end is left over**, so it becomes an Alternate Port and is blocked. The triangle no longer has a loop.

![[Spanning Tree Port Roles|692]]

### Port States

A port's **state** is what it's doing with **[[OSI Model#Network Frame|Frames]]** right now. It's separate from its role, which is the job it was given.[^cisco-rstp] Rapid PVST+ has only 3 states:[^cisco-rstp]

| State          | Forwards Frames? | Learns MAC Addresses? |
| -------------- | ---------------- | --------------------- |
| **Discarding** | No               | No                    |
| **Learning**   | No               | Yes                   |
| **Forwarding** | Yes              | Yes                   |

- **Discarding:** the port drops data Frames and doesn't learn MAC addresses. Classic STP's disabled, blocking and listening states were merged into this one.[^cisco-rstp][^wiki-stp] An **[[#Alternate Port]]** stays in this state, but it still receives BPDUs.[^cisco-rstp][^wiki-stp]
- **Learning:** the port still doesn't forward Frames, but it adds their source MAC addresses to its **[[#MAC Address Table]]**.[^wiki-stp][^cisco-rstp]
- **Forwarding:** normal operation. The port receives and forwards Frames, and keeps learning MAC addresses.[^wiki-stp][^cisco-rstp]

### PortFast

PortFast makes a port go straight to the **Forwarding** state when it comes up, instead of moving through the in-between **[[#Port States]]** first.[^cisco-portfast][^cisco-rstp] It's off by default, and an admin turns it on for ports that connect to an end device, such as a PC or server, so the device can use the network straight away.[^cisco-portfast] Without it, the port has to wait for Spanning Tree to converge before it forwards.[^cisco-portfast]

The risk is a **[[#Switch]]** being plugged into a PortFast port by mistake. Because the port forwards straight away, Spanning Tree may not detect and block the loop, so Frames can loop and cause a **[[#Broadcast|broadcast storm]]**.[^cisco-portfast]

### BPDU Guard

**BPDU Guard** shuts a port down as soon as a BPDU arrives on it. It's used on **[[#PortFast]]** ports, which should only connect to end devices.[^cisco-portfast]

Only switches send BPDUs, so a port connected to a PC or server should never receive one.[^cisco-portfast] If it does, something like an unauthorised switch has been plugged in, which Cisco calls an invalid configuration.[^cisco-portfast]

When that happens, the switch puts the port into the **error-disabled** state, so it stops forwarding Frames. It stays down until an admin brings it back manually.[^cisco-portfast] This stops a switch plugged into a PortFast port by mistake from creating the loop described above.[^cisco-portfast]

- `spanning-tree portfast bpduguard default` turns it on, in global config, for every port that's running PortFast[^cisco-portfast]
- `spanning-tree bpduguard enable` turns it on for one port, even one without PortFast[^cisco-portfast]

---
## References

[^wiki-switch]: [Wikipedia: Network switch](https://en.wikipedia.org/wiki/Network_switch) — a switch connects devices on a network, works at Layer 2, and learns the MAC addresses of connected devices so it only forwards data to the port of the destination device
[^wiki-mac]: [Wikipedia: MAC address](https://en.wikipedia.org/wiki/MAC_address) — MAC addresses are 48 bits, identify a network interface, and are written as six groups of two hexadecimal digits
[^wiki-bridge]: [Wikipedia: Bridging (networking)](https://en.wikipedia.org/wiki/Bridging_(networking)#Transparent_bridging) — the table records which port each address is reachable through, an unknown destination is flooded to every port except the one it came in on, the destination device gets the flooded Frame and replies, and that reply creates its entry so later Frames go out of one port only
[^wiki-vlan]: [Wikipedia: VLAN](https://en.wikipedia.org/wiki/VLAN) — a VLAN is a broadcast domain partitioned and isolated at Layer 2, separating ports into VLANs separates their traffic as if each group had its own switch, switches don't pass traffic between VLANs, VLAN tagging lets a single trunk carry data for multiple VLANs while without tagging each VLAN runs over its own cable, and trunks are often switch-to-switch links rather than links to hosts
[^wiki-dot1q]: [Wikipedia: IEEE 802.1Q](https://en.wikipedia.org/wiki/IEEE_802.1Q) — 802.1Q adds a tag to each Frame to show which VLAN it belongs to, and a Frame without a VLAN tag is assumed to be on the native VLAN
[^wiki-stp]: [Wikipedia: Spanning Tree Protocol](https://en.wikipedia.org/wiki/Spanning_Tree_Protocol) — STP blocks ports on redundant links between switches to build a loop-free topology; the root bridge is the bridge with the lowest bridge ID, which is the bridge priority followed by the MAC address, with MAC addresses compared only if the priorities are equal; the default priority is 32,768 and can only be set in multiples of 4096; BPDUs are exchanged every 2 seconds by default; every non-root bridge assigns one root port, each switch adds the cost of its own path to the cost received from its neighbours, the 802.1D-1998 path costs are 100 for 10 Mbit/s, 19 for 100 Mbit/s, 4 for 1 Gbit/s and 2 for 10 Gbit/s, root port ties are broken by the lowest sender bridge ID and then the lowest sender port ID, on a segment the bridge with the lower bridge ID provides the designated port when costs tie, ports that are neither root nor designated are blocked and send or receive no user data, and BPDUs are still received in the blocking state; in the port states, no user data is sent or received over a blocking port, a listening port doesn't populate the MAC table or forward frames, a learning port doesn't yet forward frames but learns source addresses and adds them to the MAC table, and a forwarding port is in normal operation receiving and forwarding frames
[^wiki-etherchannel]: [Wikipedia: EtherChannel](https://en.wikipedia.org/wiki/EtherChannel) — EtherChannel groups several physical Ethernet links into one logical link
[^ciscopress-mac-table]: [Cisco Press: The MAC Address Table (7.3)](https://www.ciscopress.com/articles/article.asp?p=3089352&seqNum=6) — one port can have many MAC addresses, which is common when it connects to another switch (7.3.4), and a MAC address that turns up on a different port has its entry replaced, so each MAC address is only on one port, and a Frame whose destination MAC address is in the table goes out that port only, while one that isn't goes out every port except the one it came in on (7.3.2)
[^ciscopress-mac-address]: [Cisco Press: Ethernet MAC Address (7.2)](https://www.ciscopress.com/articles/article.asp?p=3089352&seqNum=5) — a device discards a Frame whose destination MAC address doesn't match its own (7.2.3), and a broadcast Frame has the destination MAC address FF-FF-FF-FF-FF-FF (48 1s), is received and processed by every device, is flooded out every switch port except the incoming one, is not forwarded by a router, and is how ARP requests are sent (7.2.5)
[^cisco-dot1q]: [Cisco: Inter-Switch Link and IEEE 802.1Q Frame Format](https://www.cisco.com/c/en/us/support/docs/lan-switching/8021q/17056-741-4.html) — a trunk carries traffic for multiple VLANs over the same link, a device knows which VLAN traffic belongs to from its VLAN tag, the trunking device inserts the tag into the original Frame before sending it over the trunk, the receiving end removes the tag and forwards the Frame to its VLAN, 802.1Q is the IEEE standard for tagging Frames on a trunk, the tag is 4 bytes inserted in the original Ethernet header between the source address and Type/Length fields, because the Frame changes the trunking device recalculates the FCS, 802.1Q doesn't tag Frames on the native VLAN but tags all others, and both ends of a trunk must be set to the same native VLAN
[^wiki-broadcast-domain]: [Wikipedia: Broadcast domain](https://en.wikipedia.org/wiki/Broadcast_domain) — each node ignores any Frame not addressed to its own MAC address or the broadcast address, routers form the boundaries between broadcast domains, and a VLAN defines a broadcast domain
[^wiki-broadcast-storm]: [Wikipedia: Broadcast storm](https://en.wikipedia.org/wiki/Broadcast_storm) — a broadcast storm is an accumulation of broadcast traffic that can use so much of the network it can no longer carry normal traffic, most commonly caused by a switching loop, where switches repeatedly rebroadcast broadcasts because a Frame has no TTL
[^cisco-rstp]: [Cisco: Understand Rapid Spanning Tree Protocol (802.1w)](https://www.cisco.com/c/en/us/support/docs/lan-switching/spanning-tree-protocol/24062-146.html) — the root port is the port closest to the root bridge in terms of path cost, and the root bridge is the only bridge without one; a port is designated if it can send the best BPDU on its segment; a port that is neither designated nor root is blocked, discards Frames and doesn't learn MAC addresses, needs to keep receiving BPDUs to stay blocked, and as an alternate port provides an alternate path to the root bridge that can replace the root port if it fails; RSTP decouples a port's role from its state, has only three port states, merges the 802.1D disabled, blocking and listening states into a single discarding state, and its state table shows discarding ports don't learn MAC addresses while learning and forwarding ports do; the alternate role corresponds to the 802.1D blocking state, which means discarding in a stable topology
[^cisco-stp-config]: [Cisco: Configuring Spanning Tree Protocol (Catalyst 9300, IOS XE 16.12)](https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst9300/software/release/16-12/configuration_guide/lyr2/b_1612_lyr2_9300_cg/configuring_spanning_tree_protocol.html) — each device acts as the root when powered up, a BPDU carries the bridge ID of the device the sender identifies as the root, superior information such as a lower bridge ID is kept, the default priority is 32768 and the hello time is 2 seconds, the priority is set in increments of 4096 and includes a 12-bit extended system ID equal to the VLAN ID, in Rapid PVST+ each VLAN runs its own spanning-tree instance with a single root, and root primary sets the priority to 24576 while root secondary changes it from 32768 to 28672
[^cisco-portfast]: [Cisco: Configuring Optional Spanning-Tree Features (Catalyst 9300, IOS XE 16.12)](https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst9300/software/release/16-12/configuration_guide/lyr2/b_1612_lyr2_9300_cg/configuring_optional_spanning_tree_features.html) — PortFast immediately brings an interface to the forwarding state, bypassing the listening and learning states, so devices on interfaces connected to a single workstation or server can connect without waiting for spanning tree to converge; PortFast is disabled on all interfaces by default; and enabling it on an interface connected to a switch or hub could prevent spanning tree from detecting and disabling loops, which could cause broadcast storms; interfaces connected to a single workstation or server should not receive BPDUs, and receiving one on a PortFast port means an invalid configuration such as the connection of an unauthorised device, so BPDU guard puts the port in the error-disabled state and you must manually put it back in service; spanning-tree portfast bpduguard default enables BPDU guard globally and shuts down ports in a PortFast operational state that receive a BPDU, and spanning-tree bpduguard enable turns it on for any port without also enabling PortFast

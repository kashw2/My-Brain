The **Root Bridge** is the switch at the centre of the tree. Every other switch works out its best path to it.[^wiki-stp] The switch with the lowest **Bridge ID** becomes the Root Bridge.[^wiki-stp]

A Bridge ID has two parts, compared in this order:[^wiki-stp]
1. **Priority:** a number you can set. The default is `32768`, and it can only be set in multiples of `4096`.[^wiki-stp][^cisco-stp-config]
2. **MAC Address:** the switch's own **[[MAC Address]]**. It's only compared if the priorities tie.[^wiki-stp]

Rapid PVST+ runs a separate Spanning Tree for each **[[VLAN]]**, so each VLAN elects its own Root Bridge.[^cisco-stp-config] To tell them apart, part of the priority field holds the VLAN ID (the **extended system ID**).[^cisco-stp-config] So a switch with the default priority shows `32768 + 10 = 32778` on VLAN 10.

## Election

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

## Primary and Secondary

With the defaults, the Root Bridge is whichever switch has the lowest MAC Address, so admins choose the root themselves by lowering its priority:[^wiki-stp]
- `spanning-tree vlan 10 root primary` sets the switch's priority for VLAN 10 to `24576`[^cisco-stp-config]
- `spanning-tree vlan 10 root secondary` sets it to `28672`[^cisco-stp-config]

`28672` is still lower than the default `32768`, so if the primary fails, the secondary has the next lowest Bridge ID and becomes the Root Bridge.[^wiki-stp][^cisco-stp-config]

---
## References

[^wiki-stp]: [Wikipedia: Spanning Tree Protocol](https://en.wikipedia.org/wiki/Spanning_Tree_Protocol) — the root bridge is the bridge with the lowest bridge ID, which is the bridge priority followed by the MAC address, with MAC addresses compared only if the priorities are equal; the default priority is 32,768 and can only be set in multiples of 4096; and BPDUs are exchanged every 2 seconds by default
[^cisco-stp-config]: [Cisco: Configuring Spanning Tree Protocol (Catalyst 9300, IOS XE 16.12)](https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst9300/software/release/16-12/configuration_guide/lyr2/b_1612_lyr2_9300_cg/configuring_spanning_tree_protocol.html) — each device acts as the root when powered up, a BPDU carries the bridge ID of the device the sender identifies as the root, superior information such as a lower bridge ID is kept, the default priority is 32768 and the hello time is 2 seconds, the priority is set in increments of 4096 and includes a 12-bit extended system ID equal to the VLAN ID, in Rapid PVST+ each VLAN runs its own spanning-tree instance with a single root, and root primary sets the priority to 24576 while root secondary changes it from 32768 to 28672

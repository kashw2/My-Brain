Virtual Local Area Network
## Purpose

A **VLAN** is a separate **[[Broadcast|broadcast domain]]** created on a **[[Switch]]**, isolated from the others at **[[Layers#2. Data Link Layer|Layer 2]]**.[^wiki-vlan]

| Port | Device | VLAN |
| ---- | ------ | ---- |
| 1    | PC     | 10   |
| 2    | Laptop | 10   |
| 3    | Server | 20   |

The PC and Laptop are both in VLAN 10, so they can reach each other. The Server is in VLAN 20, so it can't reach either of them without a **[[Router]]**.[^cisco-int]

### Terminology
 - **[[VLAN ID]]**: The number that identifies a VLAN, from 1 to 4094[^wiki-dot1q]
 - **[[Access Port]]**: A switch port that belongs to one VLAN and sends its Frames without a VLAN tag[^cisco-int]
 - **[[Trunk]]**: A single link that carries Frames for several VLANs, with each Frame tagged with its VLAN (802.1Q)
 - **[[Voice VLAN]]**: A second VLAN on an Access Port for an IP phone, keeping its voice traffic apart from the data of the device plugged into the phone[^cisco-int]
 - **[[SVI]] (Switch Virtual Interface)**: A virtual interface that represents a VLAN to the switch's routing function, used to route between VLANs or to give the switch an IP address[^cisco-int]
 - **[[Inter-VLAN Routing]]**: Sending traffic from one VLAN to another, which needs a Router or Layer 3 switch[^cisco-int]

---

## References

[^wiki-vlan]: [Wikipedia: VLAN](https://en.wikipedia.org/wiki/VLAN) — a VLAN is a broadcast domain partitioned and isolated at the data link layer (Layer 2)
[^cisco-int]: [Cisco: Catalyst 2960 Configuring Interface Characteristics](https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst2960/software/release/12-2_55_se/configuration/guide/scg_2960/swint.html) — devices in different VLANs can't communicate without a Layer 3 device to route between them, an access port carries the traffic of only one VLAN (unless set up as a voice VLAN port) with no VLAN tagging, an access port with an IP phone can use one VLAN for voice and another for data from a device attached to the phone, and an SVI represents a VLAN to the routing function and is used to route between VLANs or give the switch IP connectivity
[^wiki-dot1q]: [Wikipedia: IEEE 802.1Q](https://en.wikipedia.org/wiki/IEEE_802.1Q#Frame_format) — the VLAN ID is a 12-bit field, 0 and 4095 are reserved, and all other values can be used as VLAN IDs

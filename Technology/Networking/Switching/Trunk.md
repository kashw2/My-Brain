A **Trunk** is one link, usually between two **[[Switch|switches]]**, that carries **[[OSI Model#Network Frame|Frames]]** for several **[[VLAN|VLANs]]**.[^cisco-dot1q][^wiki-vlan] Without one, the switches would need a separate cable for each VLAN.[^wiki-vlan]

A Frame has no field saying which VLAN it belongs to, so the sending switch inserts an **802.1Q** tag holding the VLAN number. The switch at the other end reads the tag, removes it, and only forwards the Frame to ports in that VLAN.[^cisco-dot1q][^wiki-vlan] End devices never see the tag.[^cisco-dot1q]

The tag is 4 bytes, inserted into the **[[OSI Model#Network Frame|Frame's header]]** after the source MAC address. Because the Frame changes, the FCS is recalculated.[^cisco-dot1q]

| Destination MAC | Source MAC | **802.1Q tag (4 bytes)** | Type/Length | Data | FCS |
| --------------- | ---------- | ------------------------ | ----------- | ---- | --- |

## Example

![[Trunk Example|692]]

The PC and Laptop are both in VLAN 10, on different switches. When the PC sends the Laptop a Frame:
1. Switch 1 adds a VLAN 10 tag and sends the Frame across the Trunk.[^cisco-dot1q]
2. Switch 2 removes the tag and sends the Frame to the Laptop. The Server, in VLAN 20, never gets a copy.[^cisco-dot1q][^wiki-vlan]

## Native VLAN

The **Native VLAN** is the one VLAN whose Frames cross a Trunk without an 802.1Q tag. Frames from every other VLAN are tagged.[^cisco-dot1q] When a switch receives a Frame on a Trunk with no tag, it treats the Frame as part of the native VLAN.[^wiki-dot1q] Both ends of a Trunk must be set to the same native VLAN.[^cisco-dot1q]

![[Native VLAN Example|692]]

---
## References

[^cisco-dot1q]: [Cisco: Inter-Switch Link and IEEE 802.1Q Frame Format](https://www.cisco.com/c/en/us/support/docs/lan-switching/8021q/17056-741-4.html) — a trunk carries traffic for multiple VLANs over the same link, a device knows which VLAN traffic belongs to from its VLAN tag, the trunking device inserts the tag into the original Frame before sending it over the trunk, the receiving end removes the tag and forwards the Frame to its VLAN, 802.1Q is the IEEE standard for tagging Frames on a trunk, the tag is 4 bytes inserted in the original Ethernet header between the source address and Type/Length fields, because the Frame changes the trunking device recalculates the FCS, 802.1Q doesn't tag Frames on the native VLAN but tags all others, and both ends of a trunk must be set to the same native VLAN
[^wiki-vlan]: [Wikipedia: VLAN](https://en.wikipedia.org/wiki/VLAN) — separating ports into VLANs separates their traffic as if each group had its own switch, switches don't pass traffic between VLANs, VLAN tagging lets a single trunk carry data for multiple VLANs while without tagging each VLAN runs over its own cable, and trunks are often switch-to-switch links rather than links to hosts
[^wiki-dot1q]: [Wikipedia: IEEE 802.1Q](https://en.wikipedia.org/wiki/IEEE_802.1Q) — a Frame without a VLAN tag is assumed to be on the native VLAN

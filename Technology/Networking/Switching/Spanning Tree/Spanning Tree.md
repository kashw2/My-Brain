Spanning Tree Protocol prevents **[[OSI Model#Network Frame|Frames]]** from being forwarded in a circle between **[[Switch|switches]]**.[^wiki-stp] This can happen whenever there's more than one path between switches, such as two switches connected by two links. When the first switch **[[Flooding|floods]]** a Frame (a **[[Broadcast|broadcast]]**, or a destination **[[MAC Address]]** not in its **[[MAC Address Table]]**), it goes out both links. The second switch floods each copy too, including back out the other link, so the Frame returns to the first switch, which floods it again, and the loop never ends.

![[Spanning Tree Example|692]]

---

- [[Root Bridge]]
- [[Port Roles]]
- [[Port States]]
- [[PortFast]]
- [[BPDU Guard]]

---
## References

[^wiki-stp]: [Wikipedia: Spanning Tree Protocol](https://en.wikipedia.org/wiki/Spanning_Tree_Protocol) — STP blocks ports on redundant links between switches to build a loop-free topology

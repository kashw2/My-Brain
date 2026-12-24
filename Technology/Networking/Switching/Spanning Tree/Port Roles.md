## Root Port

A **Root Port** is the one port on a non-root **[[Switch]]** with the best path to the **[[Root Bridge]]**. Every switch except the root bridge has exactly one, and the root bridge has none.[^wiki-stp][^cisco-rstp]

"Best" means the lowest **root path cost**. Each link has a cost, and a switch adds the cost of its own link to the cost its neighbour reports, so the root path cost is the total along the way to the root.[^wiki-stp] Faster links cost less:[^wiki-stp]

| Speed    | Cost |
| -------- | ---- |
| 10 Mbps  | 100  |
| 100 Mbps | 19   |
| 1 Gbps   | 4    |
| 10 Gbps  | 2    |

If two ports tie on cost, the switch picks the port whose neighbour has the lower Bridge ID. If that ties too, because both links go to the same neighbour, it picks the one connected to the neighbour's lower port ID.[^wiki-stp]

## Designated Port

Each link has one **Designated Port**: the end that can send the best path to the root onto that link, which is the end with the lowest root path cost. It forwards **[[OSI Model#Network Frame|Frames]]** onto the link.[^cisco-rstp][^wiki-stp] If both ends tie on cost, the switch with the lower Bridge ID wins.[^wiki-stp]

On a link from the root bridge, the root's end is the Designated Port, because its root path cost is 0 and no other port can beat it.[^wiki-stp][^cisco-rstp]

## Alternate Port

A port that is neither a Root Port nor a Designated Port becomes an **Alternate Port**. It's blocked: it doesn't forward Frames or learn MAC addresses.[^cisco-rstp][^wiki-stp] It still receives BPDUs, and it's a backup path to the root bridge, so it can take over if the Root Port fails.[^cisco-rstp][^wiki-stp]

Only one end of a blocked link is blocked. The other end is still a Designated Port, and one blocked end is enough to break the loop.[^wiki-stp]

## Example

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

---
## References

[^wiki-stp]: [Wikipedia: Spanning Tree Protocol](https://en.wikipedia.org/wiki/Spanning_Tree_Protocol) — STP blocks ports on redundant links between switches to build a loop-free topology; every non-root bridge assigns one root port, each switch adds the cost of its own path to the cost received from its neighbours, the 802.1D-1998 path costs are 100 for 10 Mbit/s, 19 for 100 Mbit/s, 4 for 1 Gbit/s and 2 for 10 Gbit/s, root port ties are broken by the lowest sender bridge ID and then the lowest sender port ID, on a segment the bridge with the lower bridge ID provides the designated port when costs tie, ports that are neither root nor designated are blocked and send or receive no user data, and BPDUs are still received in the blocking state
[^cisco-rstp]: [Cisco: Understand Rapid Spanning Tree Protocol (802.1w)](https://www.cisco.com/c/en/us/support/docs/lan-switching/spanning-tree-protocol/24062-146.html) — the root port is the port closest to the root bridge in terms of path cost, and the root bridge is the only bridge without one; a port is designated if it can send the best BPDU on its segment; a port that is neither designated nor root is blocked, discards Frames and doesn't learn MAC addresses, needs to keep receiving BPDUs to stay blocked, and as an alternate port provides an alternate path to the root bridge that can replace the root port if it fails

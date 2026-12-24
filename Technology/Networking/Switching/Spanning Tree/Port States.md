A port's **state** is what it's doing with **[[OSI Model#Network Frame|Frames]]** right now. It's separate from its role, which is the job it was given.[^cisco-rstp] Rapid PVST+ has only 3 states:[^cisco-rstp]

| State          | Forwards Frames? | Learns MAC Addresses? |
| -------------- | ---------------- | --------------------- |
| **Discarding** | No               | No                    |
| **Learning**   | No               | Yes                   |
| **Forwarding** | Yes              | Yes                   |

- **Discarding:** the port drops data Frames and doesn't learn MAC addresses. Classic STP's disabled, blocking and listening states were merged into this one.[^cisco-rstp][^wiki-stp] An **[[Port Roles#Alternate Port|Alternate Port]]** stays in this state, but it still receives BPDUs.[^cisco-rstp][^wiki-stp]
- **Learning:** the port still doesn't forward Frames, but it adds their source MAC addresses to its **[[MAC Address Table]]**.[^wiki-stp][^cisco-rstp]
- **Forwarding:** normal operation. The port receives and forwards Frames, and keeps learning MAC addresses.[^wiki-stp][^cisco-rstp]

---
## References

[^cisco-rstp]: [Cisco: Understand Rapid Spanning Tree Protocol (802.1w)](https://www.cisco.com/c/en/us/support/docs/lan-switching/spanning-tree-protocol/24062-146.html) — RSTP decouples a port's role from its state, has only three port states, merges the 802.1D disabled, blocking and listening states into a single discarding state, and its state table shows discarding ports don't learn MAC addresses while learning and forwarding ports do; a blocked port needs to keep receiving BPDUs to stay blocked; the alternate role corresponds to the 802.1D blocking state, which means discarding in a stable topology
[^wiki-stp]: [Wikipedia: Spanning Tree Protocol](https://en.wikipedia.org/wiki/Spanning_Tree_Protocol) — BPDUs are still received in the blocking state; in the port states, no user data is sent or received over a blocking port, a listening port doesn't populate the MAC table or forward frames, a learning port doesn't yet forward frames but learns source addresses and adds them to the MAC table, and a forwarding port is in normal operation receiving and forwarding frames

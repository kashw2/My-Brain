**Flooding** is sending a **[[PDU#Network Frame|Frame]]** out of every port except the one it arrived on.[^wiki-bridge]

A switch floods when the destination MAC address isn't in its **[[MAC Address Table]]**, so it doesn't know which port leads to the device. Sending a copy out of every port means the Frame still reaches the device, wherever it is.[^ciscopress-mac-table][^wiki-bridge] When that device replies, the switch learns its port, so later Frames to it go out of that one port only.[^wiki-bridge]

A switch only floods out of ports in the **Forwarding** state (see **[[Port States]]**). A port in Discarding or Learning doesn't forward Frames, so it gets no copy, not even of a **[[Broadcast]]**.[^wiki-stp]

With **[[VLAN|VLANs]]**, a switch only floods a Frame out of ports in the same VLAN as the port it arrived on.[^cisco-vlan]

---
## References

[^wiki-bridge]: [Wikipedia: Bridging (networking)](https://en.wikipedia.org/wiki/Bridging_(networking)#Transparent_bridging) — an unknown destination is flooded to every port except the one it came in on, the destination device gets the flooded Frame and replies, and that reply creates its entry so later Frames go out of one port only
[^ciscopress-mac-table]: [Cisco Press: The MAC Address Table (7.3)](https://www.ciscopress.com/articles/article.asp?p=3089352&seqNum=6) — a Frame whose destination MAC address isn't in the table goes out every port except the one it came in on (7.3.2)
[^wiki-stp]: [Wikipedia: Spanning Tree Protocol](https://en.wikipedia.org/wiki/Spanning_Tree_Protocol) — no user data is sent or received over a blocking port, a listening port doesn't forward frames, a learning port doesn't yet forward frames, and a forwarding port is in normal operation receiving and forwarding frames
[^cisco-vlan]: [Cisco: Catalyst 2960 Configuring VLANs](https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst2960/software/release/12-2_55_se/configuration/guide/scg_2960/swvlan.html) — packets are flooded only to end stations in the same VLAN

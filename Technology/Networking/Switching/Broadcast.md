A **Broadcast** is a **[[OSI Model#Network Frame|Frame]]** addressed to every device on the local network. Its destination **[[MAC Address]]** is `FF:FF:FF:FF:FF:FF`, which is all 48 bits set to `1`.[^ciscopress-mac-address]

- **The switch always [[Flooding|floods]] it** out of every port except the one it arrived on.[^ciscopress-mac-address]
- **Every device accepts it.** A device keeps a Frame addressed to its own MAC address or to the broadcast address, and ignores the rest.[^wiki-broadcast-domain] So a Broadcast is read by every device, not just one.[^ciscopress-mac-address]

A Broadcast reaches every device in its **[[VLAN]]** and stops there. Routers don't forward it, and each VLAN is separate. The area a Broadcast can reach is called a **broadcast domain**.[^ciscopress-mac-address][^wiki-broadcast-domain]

## What a Device Does With One

A Broadcast is the sender looking for someone, like asking a question out loud to a room. Each device that gets one:
1. Accepts it, because it's addressed to the broadcast address.[^wiki-broadcast-domain]
2. Unwraps the Frame and passes the contents up to the protocol they're for, such as **[[Routing#ARP|ARP]]**.[^ciscopress-mac-address]
3. Checks whether the message is about itself. Almost every device finds it isn't, and drops it.

![[Routing#ARP Request Example]]

Ignoring a Broadcast still takes work, because every device has to read it first.[^ciscopress-mac-address] In a **[[Spanning Tree|loop]]**, the copies keep circling and pile up into a **broadcast storm**, which can use up so much of the network that normal traffic can't get through.[^wiki-broadcast-storm]

---
## References

[^ciscopress-mac-address]: [Cisco Press: Ethernet MAC Address (7.2)](https://www.ciscopress.com/articles/article.asp?p=3089352&seqNum=5) — a broadcast Frame has the destination MAC address FF-FF-FF-FF-FF-FF (48 1s), is received and processed by every device, is flooded out every switch port except the incoming one, is not forwarded by a router, and is how ARP requests are sent (7.2.5)
[^wiki-broadcast-domain]: [Wikipedia: Broadcast domain](https://en.wikipedia.org/wiki/Broadcast_domain) — each node ignores any Frame not addressed to its own MAC address or the broadcast address, routers form the boundaries between broadcast domains, and a VLAN defines a broadcast domain
[^wiki-broadcast-storm]: [Wikipedia: Broadcast storm](https://en.wikipedia.org/wiki/Broadcast_storm) — a broadcast storm is an accumulation of broadcast traffic that can use so much of the network it can no longer carry normal traffic, most commonly caused by a switching loop, where switches repeatedly rebroadcast broadcasts because a Frame has no TTL

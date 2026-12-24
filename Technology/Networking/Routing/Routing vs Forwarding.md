Routers never ask other routers where to send a Packet while it is travelling. The work is split into two jobs:
- **Routing** runs in the background all the time. Routers exchange information with their neighbours using **[[Routing Protocols]]** to build their **[[Routing Table|Routing Tables]]**.
- **Forwarding** happens for every Packet. The router looks up the destination IP address in its Routing Table and sends the Packet to the listed next hop.

All the knowledge gathering happens before the Packet arrives, so forwarding is a single lookup.

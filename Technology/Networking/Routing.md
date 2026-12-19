## Purpose

**Routing** is how a **[[OSI Model#Packet|Packet]]** gets from its source to a destination on a different network. It happens at the **[[OSI Model#3. Network Layer|Network Layer]]** and is carried out by **[[#Router|Routers]]**.

No single router knows the whole path. Each router only picks the next **[[#Hop]]** that gets the Packet closer, and this repeats until the Packet reaches the destination's network.

### Terminology
 - **[[#Router]]**: A device that connects networks and forwards Packets between them using IP addresses
 - **[[#Hop]]**: One step of the journey, from one device to the next
 - **[[#Routing Table]]**: The list a Router checks to decide where to send each Packet
 - **[[#Prefix]]**: A range of IP addresses, written like `31.91.0.0/16`
 - **[[#Default Route]]**: The route used when nothing more specific matches, written `0.0.0.0/0`
 - **[[#NAT (Network Address Translation)|NAT]]**: Rewriting a Packet's IP addresses as it passes between networks, such as swapping a private address for a public one[^rfc2663]

---

## Router

A **Router** connects two or more networks. It reads the destination IP address of each **[[OSI Model#Packet|Packet]]** and forwards it towards that address.[^wiki-router]

## Hop

A **Hop** is one step of the journey between two devices on the same local network, such as a PC to its home router, or one router to the next.

Two layers work together at every hop:

|                         | Layer 2 (Data Link)               | Layer 3 (Network)                                     |
| ----------------------- | --------------------------------- | ----------------------------------------------------- |
| Address used            | MAC address                       | IP address                                            |
| Scope                   | One hop, within one local network | End to end, across many networks                      |
| Read by                 | Switches                          | Routers                                               |
| Changes at each router? | Yes, a new Frame every hop        | No, the destination stays the same for the whole trip |

Switches forward Frames using MAC addresses,[^wiki-switch] while routers forward Packets using IP addresses.[^wiki-router]

At each router the **[[OSI Model#Network Frame|Frame]]** is removed, the IP address is read, and the Packet is wrapped in a new Frame addressed to the next device.[^rfc1812] The new Frame has new MAC addresses: the source is the router's own MAC address, and the destination is the next device's MAC address, found with **[[#ARP]]**.[^rfc1812] The **[[OSI Model#2. Data Link Layer|Data Link Layer]]** only ever delivers a Frame across one hop, while the **[[OSI Model#3. Network Layer|Network Layer]]** gets the Packet to its final destination.

### ARP

**ARP (Address Resolution Protocol)** finds the MAC address that belongs to an IP address on the local network. A device uses it to fill in the destination MAC address of the next Frame.[^rfc826]

#### ARP Request Example

The PC (`192.168.1.38`) wants to send a Frame to the Home router (`192.168.1.1`), but doesn't know the router's MAC address yet. So it sends an ARP request as a **[[Switching#Broadcast|Broadcast]]**, asking "Who has `192.168.1.1`?".[^rfc826]

| Device      | IP address     | Is it `192.168.1.1`? | What it does                                        |
| ----------- | -------------- | -------------------- | --------------------------------------------------- |
| Printer     | `192.168.1.20` | No                   | Drops it                                            |
| Laptop      | `192.168.1.42` | No                   | Drops it                                            |
| Home router | `192.168.1.1`  | Yes                  | Replies straight to the PC with `EE:EE:EE:EE:EE:EE` |

The router is the only one that replies.[^rfc826] If the Printer or Laptop already had the PC in its ARP table, it would update that entry with the PC's MAC address, but it wouldn't add a new one.[^rfc826]

## Example Journey

Sending a request from `192.168.1.38` (a device on a home network) to `31.91.21.8` (a server on an external network):

1. **The device** sees `31.91.21.8` is not on the local network, so it sends the Packet to the home router (the default gateway, such as `192.168.1.1`).[^rfc1122] It uses **[[#ARP]]** to find the router's MAC address and puts it in the Frame.
2. **The home router** removes the Frame and reads the destination `31.91.21.8`. It swaps the private source address `192.168.1.38` for the home's public IP address (**[[#NAT (Network Address Translation)|NAT]]**), then sends the Packet to the ISP in a new Frame.
3. **Each router on the internet** removes the Frame, reads `31.91.21.8`, picks the next router from its **[[#Routing Table]]**, and wraps the Packet in a new Frame.
4. **The last router**, on the destination's network, uses **[[#ARP]]** to find the MAC address of `31.91.21.8` and delivers the Frame directly to it.
5. **The destination** **[[OSI Model#Decapsulation|decapsulates]]** the Frame back into the Packet, Segment and Data.

![[Example Journey]]

### NAT (Network Address Translation)

See **[[NAT]]** for the full note.

Addresses such as `192.168.x.x` are private. They can't be used on the internet[^rfc1918], and many homes use the same ones. The home router swaps the private source address for its public IP address, and keeps a table of which device sent what so replies can be passed back to the right device.[^rfc3022]

This means the source IP address changes once, at the home router. The destination IP address stays the same for the whole trip.

---

## Routing vs Forwarding

Routers never ask other routers where to send a Packet while it is travelling. The work is split into two jobs:
- **Routing** runs in the background all the time. Routers exchange information with their neighbours using **[[#Routing Protocols]]** to build their **[[#Routing Table|Routing Tables]]**.
- **Forwarding** happens for every Packet. The router looks up the destination IP address in its Routing Table and sends the Packet to the listed next hop.

All the knowledge gathering happens before the Packet arrives, so forwarding is a single lookup.

## Routing Table

A **Routing Table** maps destination networks (**[[#Prefix|Prefixes]]**) to the next hop:

| Destination network | Next hop |
| ------------------- | -------- |
| `31.91.21.0/24`     | Router C |
| `31.91.0.0/16`      | Router B |
| `0.0.0.0/0`         | ISP      |

A device's own routing table can be viewed with `ip route`.[^ip-route]

### Prefix

A **Prefix** is a range of IP addresses, written as an address followed by a slash and a number.[^rfc4632] The number is how many leading bits of the address must match, so a bigger number means a smaller, more specific range:
- `/0` covers every address
- `/16` covers 65,536 addresses
- `/24` covers 256 addresses
- `/32` covers a single address

For every bit that you add to a prefix you halve the total number of available addresses in the prefix. This also works for the inverse, for every bit that you take away, you double your total number of available addresses in your prefix.[^rfc4632]

### Longest Prefix Match

When more than one entry matches, the router picks the most specific one (the longest **[[IP Address#Prefix|prefix]]**).[^rfc1812][^rfc4632]

For `31.91.21.8`, all three entries in the table above match. The `/24` entry is the most specific, so the Packet goes to Router C.

### Default Route

The **Default Route** (`0.0.0.0/0`) matches every address. It means "if nothing more specific matches, send it here".[^wiki-default] A home router's table is mostly just the local network plus a Default Route pointing to the ISP.

---

## Route Aggregation

**Route Aggregation** (also called summarisation) is combining several smaller networks into one bigger block when announcing them to other networks.[^rfc4632] It changes what a network tells others, not which networks it keeps track of:
1. The destination's ISP has customer networks such as `31.91.21.0/24` and `31.91.22.0/24`.
2. It keeps every one of them in its own routing table, so it can deliver to the right customer.
3. It announces only one block that covers them all: "send anything in `31.91.0.0/16` to me".
4. Routers far away store that one entry instead of up to 256.
5. Once a Packet reaches that ISP, **[[#Longest Prefix Match]]** picks the matching `/24` over the `/16`.

Without aggregation, every router in the default-free zone would need an entry for every small network on the internet.[^rfc4632]

![[Route Aggregation]]

### What Counts as Aggregation

A router is aggregating when it announces one bigger block in place of several smaller networks it holds. The size of its table doesn't show this:
- A transit provider holds about a million entries but aggregates nothing in this example. It stores aggregates that other networks announced.
- An ISP with three entries is aggregating if it announces `120.40.0.0/16` in place of its `/24`s, and isn't if it announces each `/24` separately.

A network normally aggregates only addresses it controls: its own block, or a bigger block it split up and handed to customers.

### Choosing the Block to Announce

The announced block should match what the network owns. `120.1.0.0/24` and `120.1.1.0/24` differ only in the last bit of the third octet, so `120.1.0.0/23` covers exactly those two. A `/22` would also cover `120.1.2.0/24` and `120.1.3.0/24`. That's fine if the network owns them, but otherwise it pulls in traffic meant for another network.

### How Default Routes Reach the Destination

A **[[#Default Route]]** doesn't search for the destination. Each one is set up to point **upstream**, towards a router with a bigger view of the internet:
1. **Home router**: its Default Route points to the ISP.
2. **ISP access router** (the one a home connects to): its Default Route points further into the ISP, towards its border routers.
3. **ISP border router**: a large ISP's border routers hold the full internet table. A small ISP's border routers point their Default Route at a larger transit provider instead.
4. **Transit provider routers**: the routers of the largest networks have no Default Route at all. They hold a route for every public network, roughly a million entries.[^cidr-report][^apnic] This is called the **default-free zone**.[^wiki-dfz]

Each step moves the Packet to a router that knows more, so following Default Routes always ends at a router with a specific match.

The default-free zone knows `31.91.0.0/16` because the destination's ISP announced it using BGP (see **[[#Routing Protocols]]**):
1. The destination's ISP tells its neighbouring networks "I can reach `31.91.0.0/16`, send it to me".[^rfc4271]
2. Those neighbours pass the announcement on to their neighbours, adding themselves to the path.[^rfc4271]
3. This continues until every default-free router has an entry for `31.91.0.0/16`, saying which neighbour leads towards it.

The announcement travels outwards from the destination, and Packets follow it back the other way. The Packet goes **up** using Default Routes until a router matches `31.91.0.0/16`, then comes **down** through more specific matches, as the table below shows.

How specific the matched entry is at each hop of the **[[#Example Journey]]**:

| Hop | Entry matched | How specific |
|---|---|---|
| Home router | `0.0.0.0/0` → ISP | Least specific (matches everything) |
| Your ISP | `0.0.0.0/0` → upstream provider, or `31.91.0.0/16` if it has the full table | Broad |
| Transit provider | `31.91.0.0/16` → destination's ISP | Broad |
| Destination's ISP | `31.91.21.0/24` → customer's router | More specific |
| Customer's router | `31.91.21.0/24` directly connected → ARP for `.8` | Final network |

Each router still makes its own decision from its own table. The Packet carries no record of earlier choices.

If a router with no Default Route has no match, the Packet is dropped and the sender is usually told "destination unreachable".[^rfc1812][^rfc792] This is what happens to a private `192.168.x.x` address on the internet, as no default-free router has a route for it.

Analogy: a local post office doesn't know every street overseas, so it sends all international mail to the national sorting centre. That centre knows which country each item goes to, the destination country's centre knows the city, and the local office there knows the street.

---

## Routing Protocols

**Routing Protocols** are how routers share what they know with their neighbours to build their **[[#Routing Table|Routing Tables]]**.

Routing Protocols work at two levels:

| | Inside one network | Between networks |
|---|---|---|
| Protocol | OSPF (or IS-IS) | BGP |
| How it works | Every router shares its links, so each router has a full map of that network[^rfc2328] | Each network announces which Prefixes it can reach, and the list of networks on the way |
| Algorithm | [[Dijkstra]]'s shortest path[^rfc2328] | BGP best path selection |
| "Best" means | Lowest total link cost, usually based on link speed[^cisco-ospf] | The operator's own policy first, then fewest networks on the path |

BGP does not measure speed or distance. Each network applies its own policy first, then prefers the path through the fewest networks.[^rfc4271][^wiki-bgp] This is why internet routes are not always the fastest or shortest geographically.

---

## References

[^rfc2663]: [RFC 2663: NAT Terminology and Considerations](https://www.rfc-editor.org/rfc/rfc2663#section-3) — NAT maps IP addresses from one network to another
[^wiki-router]: [Wikipedia: Router (computing)](https://en.wikipedia.org/wiki/Router_(computing)) — routers are Layer 3 devices that forward Packets hop by hop using their routing tables
[^wiki-switch]: [Wikipedia: Network switch](https://en.wikipedia.org/wiki/Network_switch) — switches forward Frames using MAC addresses at Layer 2
[^rfc1812]: [RFC 1812: Requirements for IP Version 4 Routers](https://www.rfc-editor.org/rfc/rfc1812#section-1) — routers replace the Frame at every hop (§1, §5.2.1.2), the new Frame is addressed to the next hop's Link Layer address (§5.2.1.2) and its source is the sending router's own (§3.2), use the longest match (§5.2.4.3), and send Destination Unreachable when they have no route (§4.3.3.1)
[^rfc826]: [RFC 826: An Ethernet Address Resolution Protocol](https://www.rfc-editor.org/rfc/rfc826) — ARP turns an IP address into a MAC address on the local network, the request is broadcast, only the station that is the target protocol address adds the sender to its table and sends a reply to the sender, and a station that already has an entry for the sender replaces the old hardware address with the new one
[^rfc1122]: [RFC 1122: Requirements for Internet Hosts](https://www.rfc-editor.org/rfc/rfc1122#page-47) — devices send directly to local destinations and everything else to a default gateway (§3.3.1)
[^rfc1918]: [RFC 1918: Address Allocation for Private Internets](https://www.rfc-editor.org/rfc/rfc1918#section-3) — 192.168.0.0/16 is private and isn't routed between networks
[^rfc3022]: [RFC 3022: Traditional IP Network Address Translator](https://www.rfc-editor.org/rfc/rfc3022#section-2.2) — the home router swaps the private source address for its public one and translates replies back to the right device
[^ip-route]: [ip-route(8) Linux manual page](https://man7.org/linux/man-pages/man8/ip-route.8.html) — `ip route` shows the routing table
[^rfc4632]: [RFC 4632: Classless Inter-domain Routing (CIDR)](https://www.rfc-editor.org/rfc/rfc4632#section-3.1) — Prefix notation and the number of addresses per prefix length (§3.1), Route Aggregation (§4.1), and longest match (§5.1)
[^wiki-default]: [Wikipedia: Default route](https://en.wikipedia.org/wiki/Default_route) — 0.0.0.0/0 matches every address and is used when nothing more specific matches
[^cidr-report]: [CIDR Report](https://www.cidr-report.org/as2.0/) — size of the global IPv4 routing table (1,088,687 prefixes on 1 Nov 2026)
[^apnic]: [APNIC Blog: BGP in 2025](https://blog.apnic.net/2026/01/08/bgp-in-2025/) — around 1.04 million IPv4 entries in the default-free zone at the end of 2025
[^wiki-dfz]: [Wikipedia: Default-free zone](https://en.wikipedia.org/wiki/Default-free_zone) — the routers that hold the full routing table and don't need a Default Route
[^rfc4271]: [RFC 4271: A Border Gateway Protocol 4 (BGP-4)](https://www.rfc-editor.org/rfc/rfc4271#section-3.1) — networks announce the prefixes they can reach (§3.1), each network adds itself to the path as the announcement is passed on (§5.1.2), and local policy is applied before the shortest path (§9.1)
[^rfc792]: [RFC 792: Internet Control Message Protocol](https://www.rfc-editor.org/rfc/rfc792#page-4) — the Destination Unreachable message
[^rfc2328]: [RFC 2328: OSPF Version 2](https://www.rfc-editor.org/rfc/rfc2328#page-161) — every router has the same map of the network (§1.1), and routes are calculated with Dijkstra's algorithm (§16.1)
[^cisco-ospf]: [Cisco: Review OSPF Frequently Asked Questions](https://www.cisco.com/c/en/us/support/docs/ip/open-shortest-path-first-ospf/9237-9.html) — OSPF link cost is calculated from the link's bandwidth
[^wiki-bgp]: [Wikipedia: Border Gateway Protocol](https://en.wikipedia.org/wiki/Border_Gateway_Protocol) — BGP routes between networks based on paths and network policies

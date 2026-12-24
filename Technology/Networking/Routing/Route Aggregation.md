**Route Aggregation** (also called summarisation) is combining several smaller networks into one bigger block when announcing them to other networks.[^rfc4632] It changes what a network tells others, not which networks it keeps track of:
1. The destination's ISP has customer networks such as `31.91.21.0/24` and `31.91.22.0/24`.
2. It keeps every one of them in its own routing table, so it can deliver to the right customer.
3. It announces only one block that covers them all: "send anything in `31.91.0.0/16` to me".
4. Routers far away store that one entry instead of up to 256.
5. Once a Packet reaches that ISP, **[[Routing Table#Longest Prefix Match|Longest Prefix Match]]** picks the matching `/24` over the `/16`.

Without aggregation, every router in the default-free zone would need an entry for every small network on the internet.[^rfc4632]

![[Route Aggregation Diagram]]

## What Counts as Aggregation

A router is aggregating when it announces one bigger block in place of several smaller networks it holds. The size of its table doesn't show this:
- A transit provider holds about a million entries but aggregates nothing in this example. It stores aggregates that other networks announced.
- An ISP with three entries is aggregating if it announces `120.40.0.0/16` in place of its `/24`s, and isn't if it announces each `/24` separately.

A network normally aggregates only addresses it controls: its own block, or a bigger block it split up and handed to customers.

## Choosing the Block to Announce

The announced block should match what the network owns. `120.1.0.0/24` and `120.1.1.0/24` differ only in the last bit of the third octet, so `120.1.0.0/23` covers exactly those two. A `/22` would also cover `120.1.2.0/24` and `120.1.3.0/24`. That's fine if the network owns them, but otherwise it pulls in traffic meant for another network.

## How Default Routes Reach the Destination

A **[[Routing Table#Default Route|Default Route]]** doesn't search for the destination. Each one is set up to point **upstream**, towards a router with a bigger view of the internet:
1. **Home router**: its Default Route points to the ISP.
2. **ISP access router** (the one a home connects to): its Default Route points further into the ISP, towards its border routers.
3. **ISP border router**: a large ISP's border routers hold the full internet table. A small ISP's border routers point their Default Route at a larger transit provider instead.
4. **Transit provider routers**: the routers of the largest networks have no Default Route at all. They hold a route for every public network, roughly a million entries.[^cidr-report][^apnic] This is called the **default-free zone**.[^wiki-dfz]

Each step moves the Packet to a router that knows more, so following Default Routes always ends at a router with a specific match.

The default-free zone knows `31.91.0.0/16` because the destination's ISP announced it using BGP (see **[[Routing Protocols]]**):
1. The destination's ISP tells its neighbouring networks "I can reach `31.91.0.0/16`, send it to me".[^rfc4271]
2. Those neighbours pass the announcement on to their neighbours, adding themselves to the path.[^rfc4271]
3. This continues until every default-free router has an entry for `31.91.0.0/16`, saying which neighbour leads towards it.

The announcement travels outwards from the destination, and Packets follow it back the other way. The Packet goes **up** using Default Routes until a router matches `31.91.0.0/16`, then comes **down** through more specific matches, as the table below shows.

How specific the matched entry is at each hop of the **[[Example Journey]]**:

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

## References

[^rfc4632]: [RFC 4632: Classless Inter-domain Routing (CIDR)](https://www.rfc-editor.org/rfc/rfc4632#section-3.1) — Route Aggregation (§4.1)
[^cidr-report]: [CIDR Report](https://www.cidr-report.org/as2.0/) — size of the global IPv4 routing table (1,088,687 prefixes on 1 Nov 2026)
[^apnic]: [APNIC Blog: BGP in 2025](https://blog.apnic.net/2026/01/08/bgp-in-2025/) — around 1.04 million IPv4 entries in the default-free zone at the end of 2025
[^wiki-dfz]: [Wikipedia: Default-free zone](https://en.wikipedia.org/wiki/Default-free_zone) — the routers that hold the full routing table and don't need a Default Route
[^rfc4271]: [RFC 4271: A Border Gateway Protocol 4 (BGP-4)](https://www.rfc-editor.org/rfc/rfc4271#section-3.1) — networks announce the prefixes they can reach (§3.1), and each network adds itself to the path as the announcement is passed on (§5.1.2)
[^rfc1812]: [RFC 1812: Requirements for IP Version 4 Routers](https://www.rfc-editor.org/rfc/rfc1812#section-1) — routers send Destination Unreachable when they have no route (§4.3.3.1)
[^rfc792]: [RFC 792: Internet Control Message Protocol](https://www.rfc-editor.org/rfc/rfc792#page-4) — the Destination Unreachable message

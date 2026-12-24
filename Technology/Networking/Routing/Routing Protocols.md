**Routing Protocols** are how routers share what they know with their neighbours to build their **[[Routing Table|Routing Tables]]**.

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

[^rfc2328]: [RFC 2328: OSPF Version 2](https://www.rfc-editor.org/rfc/rfc2328#page-161) — every router has the same map of the network (§1.1), and routes are calculated with Dijkstra's algorithm (§16.1)
[^cisco-ospf]: [Cisco: Review OSPF Frequently Asked Questions](https://www.cisco.com/c/en/us/support/docs/ip/open-shortest-path-first-ospf/9237-9.html) — OSPF link cost is calculated from the link's bandwidth
[^rfc4271]: [RFC 4271: A Border Gateway Protocol 4 (BGP-4)](https://www.rfc-editor.org/rfc/rfc4271#section-3.1) — local policy is applied before the shortest path (§9.1)
[^wiki-bgp]: [Wikipedia: Border Gateway Protocol](https://en.wikipedia.org/wiki/Border_Gateway_Protocol) — BGP routes between networks based on paths and network policies

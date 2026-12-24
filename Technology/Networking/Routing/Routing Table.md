A **Routing Table** maps destination networks (**[[Prefix|Prefixes]]**) to the next hop:

| Destination network | Next hop |
| ------------------- | -------- |
| `31.91.21.0/24`     | Router C |
| `31.91.0.0/16`      | Router B |
| `0.0.0.0/0`         | ISP      |

A device's own routing table can be viewed with `ip route`.[^ip-route]

## Longest Prefix Match

When more than one entry matches, the router picks the most specific one (the longest **[[Prefix|prefix]]**).[^rfc1812][^rfc4632]

For `31.91.21.8`, all three entries in the table above match. The `/24` entry is the most specific, so the Packet goes to Router C.

## Default Route

The **Default Route** (`0.0.0.0/0`) matches every address. It means "if nothing more specific matches, send it here".[^wiki-default] A home router's table is mostly just the local network plus a Default Route pointing to the ISP.

---

## References

[^ip-route]: [ip-route(8) Linux manual page](https://man7.org/linux/man-pages/man8/ip-route.8.html) — `ip route` shows the routing table
[^rfc1812]: [RFC 1812: Requirements for IP Version 4 Routers](https://www.rfc-editor.org/rfc/rfc1812#section-1) — routers use the longest match (§5.2.4.3)
[^rfc4632]: [RFC 4632: Classless Inter-domain Routing (CIDR)](https://www.rfc-editor.org/rfc/rfc4632#section-3.1) — longest match (§5.1)
[^wiki-default]: [Wikipedia: Default route](https://en.wikipedia.org/wiki/Default_route) — 0.0.0.0/0 matches every address and is used when nothing more specific matches

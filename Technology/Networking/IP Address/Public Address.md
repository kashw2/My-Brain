A **Public Address** is unique across the whole internet.[^rfc1918] IANA hands out blocks to the Regional Internet Registries, which hand smaller blocks to ISPs, which assign them to their customers.[^rfc4632] A home gets one from its ISP, and the home router shares it with every device inside using **[[NAT]]**.[^rfc3022]

---

## References

[^rfc1918]: [RFC 1918: Address Allocation for Private Internets](https://www.rfc-editor.org/rfc/rfc1918#section-3) — globally unique addresses (§3)
[^rfc4632]: [RFC 4632: Classless Inter-domain Routing (CIDR)](https://www.rfc-editor.org/rfc/rfc4632#section-3.1) — IANA allocates blocks to the Regional Internet Registries, which allocate smaller blocks to ISPs, which pass addresses on to their customers (§3.1)
[^rfc3022]: [RFC 3022: Traditional IP Network Address Translator](https://www.rfc-editor.org/rfc/rfc3022#section-1) — home users have a single IP address assigned to their router by their provider, and NAPT lets every device in the network share it (§1)

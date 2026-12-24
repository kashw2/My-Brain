Before **[[Prefix|Prefixes]]**, an address's leading bits decided where the **[[IP Address Structure#Network and Host Parts|Network and Host Parts]]** split. There were three formats, called **Classes**:[^rfc791]

| Class | Leading bits | Network Part  | Host Part    | As a Prefix | First Octet    |
| ----- | ------------ | ------------- | ------------ | ----------- | -------------- |
| A     | `0`          | First 8 bits  | Last 24 bits | `/8`        | `0` to `127`   |
| B     | `10`         | First 16 bits | Last 16 bits | `/16`       | `128` to `191` |
| C     | `110`        | First 24 bits | Last 8 bits  | `/24`       | `192` to `223` |

The leading bits are why the first Octet shows the Class. `192` is `11000000`, which starts with `110`, so `192.168.1.38` is Class C.

RFC 791 counts the network bits after the leading bits (7, 14 and 21), but the leading bits are part of the Network Part too. That's why Class A, B and C networks are the same as `/8`, `/16` and `/24` Prefixes.[^rfc4632][^rfc1918]

Only three network sizes were possible, so Prefixes replaced Classes to allow any power-of-two size.[^rfc4632]

---

## References

[^rfc791]: [RFC 791: Internet Protocol](https://www.rfc-editor.org/rfc/rfc791#section-2.3) — an address comes in three classes whose leading bits set the network and local parts (§2.3)
[^rfc4632]: [RFC 4632: Classless Inter-domain Routing (CIDR)](https://www.rfc-editor.org/rfc/rfc4632#section-3.1) — legacy Class B and C networks are the same as /16 and /24 prefixes, and prefixes replaced the three fixed network sizes with any power-of-two size (§3.1)
[^rfc1918]: [RFC 1918: Address Allocation for Private Internets](https://www.rfc-editor.org/rfc/rfc1918#section-3) — which class networks each of the three private ranges covers in pre-CIDR terms (§3)

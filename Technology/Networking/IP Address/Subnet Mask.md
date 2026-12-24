A **Subnet Mask** is a **[[Prefix]]** written out as 32 bits: `1`s for the **[[IP Address Structure#Network and Host Parts|Network Part]]**, then `0`s for the Host Part.[^rfc4632] So the Prefix is simply the count of `1`s:

| Mask              | Binary                                | Prefix |
| ----------------- | ------------------------------------- | ------ |
| `255.255.255.0`   | `11111111.11111111.11111111.00000000` | `/24`  |
| `255.255.255.192` | `11111111.11111111.11111111.11000000` | `/26`  |

To work out a mask's Prefix and address count, see **[[Subnetting]]**.

## Masking

Masking an address keeps the bits under the `1`s and zeroes the rest, leaving the **[[Network and Broadcast Addresses|Network Address]]**: `192.168.1.38` masked with `255.255.255.0` is `192.168.1.0`.[^rfc4632] A device masks the destination and its own address, and if they match, the destination is on its network.[^rfc1122]

---

## References

[^rfc4632]: [RFC 4632: Classless Inter-domain Routing (CIDR)](https://www.rfc-editor.org/rfc/rfc4632#section-3.1) — a prefix length is the same as a mask whose first bits are ones and the rest zeros, used to extract the network portion (§3.1), and the mask must be contiguous (§5.1)
[^rfc1122]: [RFC 1122: Requirements for Internet Hosts](https://www.rfc-editor.org/rfc/rfc1122#page-47) — a device uses its address mask to extract the network bits of the destination and of its own address, compares them, and sends directly when they match (§3.3.1.1)

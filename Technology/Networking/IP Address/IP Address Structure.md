An **[[IPv4]]** address is 32 bits long, split into four Octets of 8 bits each.[^rfc791] It's written in Dotted Decimal: each Octet as a decimal number from 0 to 255, separated by dots.[^wiki-dotdec]

|         | Octet 1    | Octet 2    | Octet 3    | Octet 4    |
| ------- | ---------- | ---------- | ---------- | ---------- |
| Decimal | `192`      | `168`      | `1`        | `38`       |
| Binary  | `11000000` | `10101000` | `00000001` | `00100110` |

An Octet is 8 bits, so it can hold 256 values. That's why each number stops at 255.

Each Octet converts to binary on its own (see **[[Binary#Converting to Binary|Converting to Binary]]**).

## Network and Host Parts

Every address is split into two parts:[^rfc4632]
 - **Network Part**: the leading bits, which say which network the device is on
 - **Host Part**: the remaining bits, which say which device it is on that network

The **[[Prefix]]** length says how many bits are in the Network Part.[^rfc4632]

For example, a home network using `192.168.1.0/24` has a 24-bit Network Part and an 8-bit Host Part:

| Device      | Address        | Network Part (first 24 bits) | Host Part (last 8 bits) |
| ----------- | -------------- | ---------------------------- | ----------------------- |
| Home router | `192.168.1.1`  | `192.168.1`                  | `1`                     |
| PC          | `192.168.1.38` | `192.168.1`                  | `38`                    |
| Phone       | `192.168.1.52` | `192.168.1`                  | `52`                    |

All three share the Network Part `192.168.1`, so they're on the same network. Each one has a different Host Part, which tells them apart.

The **[[Prefix]]** decides where the split is, so whether two addresses are on the same network depends on it. With `/24`, `192.168.2.38` is on a different network from `192.168.1.38`:

| Address        | Prefix | Network Part | Host Part | Network                      |
| -------------- | ------ | ------------ | --------- | ---------------------------- |
| `192.168.1.38` | `/24`  | `192.168.1`  | `38`      | `192.168.1.0/24`             |
| `192.168.2.38` | `/24`  | `192.168.2`  | `38`      | `192.168.2.0/24` (different) |

With `/16`, the third Octet moves into the Host Part, so the same two addresses are on the same network:

| Address        | Prefix | Network Part | Host Part | Network                 |
| -------------- | ------ | ------------ | --------- | ----------------------- |
| `192.168.1.38` | `/16`  | `192.168`    | `1.38`    | `192.168.0.0/16`        |
| `192.168.2.38` | `/16`  | `192.168`    | `2.38`    | `192.168.0.0/16` (same) |

A device compares the destination's Network Part with its own. If they match, it sends the **[[PDU#Packet|Packet]]** straight to the destination. If they don't, it sends it to the router (see **[[Example Journey]]**).[^rfc1122]

---

## References

[^rfc791]: [RFC 791: Internet Protocol](https://www.rfc-editor.org/rfc/rfc791#section-2.3) — an address is four Octets (32 bits) (§2.3), in version 4 of IP (§3.1)
[^wiki-dotdec]: [Wikipedia: Dot-decimal notation](https://en.wikipedia.org/wiki/Dot-decimal_notation) — IPv4 addresses are written as four decimal numbers from 0 to 255, separated by dots
[^rfc4632]: [RFC 4632: Classless Inter-domain Routing (CIDR)](https://www.rfc-editor.org/rfc/rfc4632#section-3.1) — an IPv4 address is split into the network number and the bits that number individual devices, and Prefix notation is an address, a slash, and the number of network bits (§3.1)
[^rfc1122]: [RFC 1122: Requirements for Internet Hosts](https://www.rfc-editor.org/rfc/rfc1122#page-47) — a device uses its address mask to extract the network bits of the destination and of its own address, compares them, sends directly when they match, and sends through a gateway when they don't (§3.3.1.1)

The first and last addresses in a network are reserved, so no device can use them:[^wiki-subnet][^rfc1122]
 - **Network Address**: the first address. Its **[[IP Address Structure#Network and Host Parts|Host Part]]** is all `0`s, and it names the network itself, such as `192.168.1.0/24`
 - **Broadcast Address**: the last address. Its Host Part is all `1`s, and a **[[PDU#Packet|Packet]]** sent to it goes to every device on the network

For `192.168.1.0/24`, the Host Part is the last 8 bits:

| Address                          | Host Part (last 8 bits)  | Use               |
| -------------------------------- | ------------------------ | ----------------- |
| `192.168.1.0`                    | `00000000`               | Network Address   |
| `192.168.1.1` to `192.168.1.254` | `00000001` to `11111110` | Devices           |
| `192.168.1.255`                  | `11111111`               | Broadcast Address |

The last address is only `.255` when the Host Part is the whole last Octet. With `/26` the Host Part is the last 6 bits, so `192.168.1.64/26` ends at `.127`:[^wiki-subnet]

| Address                           | Host Part (last 6 bits) | Use               |
| --------------------------------- | ----------------------- | ----------------- |
| `192.168.1.64`                    | `000000`                | Network Address   |
| `192.168.1.65` to `192.168.1.126` | `000001` to `111110`    | Devices           |
| `192.168.1.127`                   | `111111`                | Broadcast Address |

To find them for any address, mask it to get the Network Address (see **[[Subnet Mask]]**), then set every Host Part bit to `1` to get the Broadcast Address.

You can also count: the Broadcast Address is the Network Address + the number of addresses − 1. For `192.168.1.64/26` that's 64 + 64 − 1 = **127**. The −1 is there because the Network Address is itself the first of the 64 addresses, so only 63 more come after it.

Losing these two leaves **254** addresses for devices in a `/24`, and **62** in a `/26`.[^wiki-subnet]

To find which network an address is in, see **[[Subnetting#Finding the Block|Finding the Block]]**.

---

## References

[^wiki-subnet]: [Wikipedia: Subnet](https://en.wikipedia.org/wiki/Subnet#Special_addresses_and_subnets) — the all-zeros and all-ones Host Part values are reserved for the network address and the broadcast address, the broadcast address is the last address in a network, a `/26` starting at `.64` has the broadcast address `.127`, and a `/24` and a `/26` hold 254 and 62 hosts
[^rfc1122]: [RFC 1122: Requirements for Internet Hosts](https://www.rfc-editor.org/rfc/rfc1122#page-47) — the host number can't be all `0`s or all `1`s except in special cases, where all `1`s is a broadcast to that network (§3.2.1.3)

Internet Protocol Address
## Purpose

An **IP Address** says where a device is on a network.[^rfc791] Every **[[PDU#Packet|Packet]]** carries a source and a destination IP address in its header, which are used to send it towards its destination.[^rfc791]

### Terminology
 - **[[#IP Address]]**: A number that says where a device is on a network[^rfc791]
 - **[[IPv4]]**: The version of IP that uses 32-bit addresses[^rfc791]
 - **[[IPv6]]**: The version of IP that uses 128-bit addresses[^rfc4291]
 - **[[IP Address Structure|Octet]]**: A group of 8 bits. An IPv4 address is 4 Octets[^rfc791]
 - **[[IP Address Structure|Dotted Decimal]]**: Writing each Octet as a decimal number from 0 to 255, separated by dots, such as `192.168.1.38`[^wiki-dotdec]
 - **[[IP Address Structure#Network and Host Parts|Network Part]]**: The leading bits of an address, which say which network it belongs to[^rfc4632]
 - **[[IP Address Structure#Network and Host Parts|Host Part]]**: The remaining bits, which say which device it is on that network[^rfc4632]
 - **[[Prefix]]**: A range of IP addresses, written like `31.91.0.0/16`
 - **[[Subnet Mask]]**: A Prefix written out in full as 32 bits, such as `255.255.255.0` for `/24`[^rfc4632]
 - **[[Network and Broadcast Addresses|Network Address]]**: The first address in a network, with the Host Part all `0`s. It names the network itself[^wiki-subnet]
 - **[[Network and Broadcast Addresses|Broadcast Address]]**: The last address in a network, with the Host Part all `1`s. It sends to every device on the network[^wiki-subnet]
 - **[[Address Class|Class]]**: The old way of splitting an address into its Network and Host Parts, fixed by its leading bits[^rfc791]
 - **[[Private Address]]**: An address that only means something inside one local network, such as `192.168.1.38`
 - **[[Public Address]]**: An address that is unique across the whole internet[^rfc1918]

---

## References

[^rfc791]: [RFC 791: Internet Protocol](https://www.rfc-editor.org/rfc/rfc791#section-2.3) — an address indicates where a device is, is four Octets (32 bits), and comes in three classes whose leading bits set the network and local parts (§2.3), the addresses in the header are used to send a Packet towards its destination (§1.4), and the header holds the source and destination addresses, in version 4 of IP (§3.1)
[^rfc4291]: [RFC 4291: IP Version 6 Addressing Architecture](https://www.rfc-editor.org/rfc/rfc4291#section-2) — IPv6 addresses are 128 bits (§2)
[^wiki-dotdec]: [Wikipedia: Dot-decimal notation](https://en.wikipedia.org/wiki/Dot-decimal_notation) — IPv4 addresses are written as four decimal numbers from 0 to 255, separated by dots
[^rfc4632]: [RFC 4632: Classless Inter-domain Routing (CIDR)](https://www.rfc-editor.org/rfc/rfc4632#section-3.1) — an IPv4 address is split into the network number and the bits that number individual devices, and a prefix length is the same as a mask whose first bits are ones and the rest zeros (§3.1)
[^wiki-subnet]: [Wikipedia: Subnet](https://en.wikipedia.org/wiki/Subnet#Special_addresses_and_subnets) — the all-zeros and all-ones Host Part values are reserved for the network address and the broadcast address, and the broadcast address is the last address in a network
[^rfc1918]: [RFC 1918: Address Allocation for Private Internets](https://www.rfc-editor.org/rfc/rfc1918#section-3) — globally unique addresses (§3)

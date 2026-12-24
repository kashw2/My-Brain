Sending a request from `192.168.1.38` (a device on a home network) to `31.91.21.8` (a server on an external network):

1. **The device** sees `31.91.21.8` is not on the local network, so it sends the Packet to the home router (the default gateway, such as `192.168.1.1`).[^rfc1122] It uses **[[ARP]]** to find the router's MAC address and puts it in the Frame.
2. **The home router** removes the Frame and reads the destination `31.91.21.8`. It swaps the private source address `192.168.1.38` for the home's public IP address (**[[#NAT (Network Address Translation)|NAT]]**), then sends the Packet to the ISP in a new Frame.
3. **Each router on the internet** removes the Frame, reads `31.91.21.8`, picks the next router from its **[[Routing Table]]**, and wraps the Packet in a new Frame.
4. **The last router**, on the destination's network, uses **[[ARP]]** to find the MAC address of `31.91.21.8` and delivers the Frame directly to it.
5. **The destination** **[[Encapsulation#Decapsulation|decapsulates]]** the Frame back into the Packet, Segment and Data.

![[Example Journey Diagram]]

## NAT (Network Address Translation)

See **[[NAT]]** for the full note.

Addresses such as `192.168.x.x` are private. They can't be used on the internet[^rfc1918], and many homes use the same ones. The home router swaps the private source address for its public IP address, and keeps a table of which device sent what so replies can be passed back to the right device.[^rfc3022]

This means the source IP address changes once, at the home router. The destination IP address stays the same for the whole trip.

---

## References

[^rfc1122]: [RFC 1122: Requirements for Internet Hosts](https://www.rfc-editor.org/rfc/rfc1122#page-47) — devices send directly to local destinations and everything else to a default gateway (§3.3.1)
[^rfc1918]: [RFC 1918: Address Allocation for Private Internets](https://www.rfc-editor.org/rfc/rfc1918#section-3) — 192.168.0.0/16 is private and isn't routed between networks
[^rfc3022]: [RFC 3022: Traditional IP Network Address Translator](https://www.rfc-editor.org/rfc/rfc3022#section-2.2) — the home router swaps the private source address for its public one and translates replies back to the right device

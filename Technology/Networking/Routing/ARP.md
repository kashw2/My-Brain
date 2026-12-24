**ARP (Address Resolution Protocol)** finds the MAC address that belongs to an IP address on the local network. A device uses it to fill in the destination MAC address of the next Frame.[^rfc826]

## ARP Request Example

The PC (`192.168.1.38`) wants to send a Frame to the Home router (`192.168.1.1`), but doesn't know the router's MAC address yet. So it sends an ARP request as a **[[Broadcast]]**, asking "Who has `192.168.1.1`?".[^rfc826]

| Device      | IP address     | Is it `192.168.1.1`? | What it does                                        |
| ----------- | -------------- | -------------------- | --------------------------------------------------- |
| Printer     | `192.168.1.20` | No                   | Drops it                                            |
| Laptop      | `192.168.1.42` | No                   | Drops it                                            |
| Home router | `192.168.1.1`  | Yes                  | Replies straight to the PC with `EE:EE:EE:EE:EE:EE` |

The router is the only one that replies.[^rfc826] If the Printer or Laptop already had the PC in its ARP table, it would update that entry with the PC's MAC address, but it wouldn't add a new one.[^rfc826]

---

## References

[^rfc826]: [RFC 826: An Ethernet Address Resolution Protocol](https://www.rfc-editor.org/rfc/rfc826) — ARP turns an IP address into a MAC address on the local network, the request is broadcast, only the station that is the target protocol address adds the sender to its table and sends a reply to the sender, and a station that already has an entry for the sender replaces the old hardware address with the new one

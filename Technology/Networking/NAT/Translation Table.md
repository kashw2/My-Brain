This only applies to **[[NAPT (Network Address Port Translation)|NAPT]]**. The Translation Table is dynamic state the router builds at runtime: a row per connection, keyed on Ports, that grows as connections open and times out when they go idle. **[[Static NAT]]** has no such table, just a fixed IP ↔ IP binding set by hand, with no Ports and no per-connection state.

The **Translation Table** maps the router's Public IP:**[[Port]]** to the Private IP:Port of the device that sent the request:[^rfc3022]

| Public IP:Port | Private IP:Port |
|---|---|
| `203.0.113.7:62001` | `192.168.1.38:51000` |

 - **The public Port makes each entry unique**: a home router has one **[[Public Address]]**, so every entry shares it[^rfc3022]
 - **The private Port is needed too**: the PC can have several connections open at once, and the Port says which one the reply belongs to[^rfc9293]
 - **The PC's OS picks the private Port**: when an app opens a connection, the OS picks a free Port for it, called an *ephemeral Port*[^rfc6056]

## Why the Source Is Rewritten

The server replies by swapping the source and destination, so whatever the router writes as the source on the way out comes back as the destination.[^rfc3022] The router writes the same `203.0.113.7:62001` into the **[[PDU#Packet|Packet]]** and into its Translation Table, so the reply always carries a key the table already has.

| Rewritten on the way out                  | Why                                                                                                                           |
| ----------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| Source IP: `192.168.1.38` → `203.0.113.7` | So the reply can reach the router. A reply addressed to a **[[Private Address]]** would be dropped on the internet[^rfc1918] |
| Source Port: `51000` → `62001`            | So the reply matches exactly one entry. Two devices can use the same private Port                                             |

The Port doesn't always change. Some NATs keep the private Port when it's free, and only pick a new one when it would clash with another entry.[^rfc4787]

---

## References

[^rfc3022]: [RFC 3022: Traditional IP Network Address Translator](https://www.rfc-editor.org/rfc/rfc3022#section-2.2) — a home router shares one public address, NAPT maps a public address and Port to a private address and Port, and the reply comes back addressed to the router's public address and Port (§2.2)
[^rfc9293]: [RFC 9293: Transmission Control Protocol (TCP)](https://www.rfc-editor.org/rfc/rfc9293#section-2.2) — Port numbers identify application services and keep separate connections apart
[^rfc6056]: [RFC 6056: Recommendations for Transport-Protocol Port Randomization](https://www.rfc-editor.org/rfc/rfc6056#section-1) — the client app normally leaves its Port unspecified, so the networking stack picks it automatically, and these are called ephemeral Ports (§1)
[^rfc1918]: [RFC 1918: Address Allocation for Private Internets](https://www.rfc-editor.org/rfc/rfc1918#section-3) — routers don't forward Packets to or from the private ranges (§3)
[^rfc4787]: [RFC 4787: NAT Behavioral Requirements for Unicast UDP](https://www.rfc-editor.org/rfc/rfc4787#section-4.2.1) — some NATs keep the private Port when it is free and pick a different one when it would clash

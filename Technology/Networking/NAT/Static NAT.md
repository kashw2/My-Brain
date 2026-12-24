A **Static NAT** is a fixed one-to-one mapping between one **[[Private Address]]** and one **[[Public Address]]**. You set the pair by hand in the router's config, so it exists before any traffic and stays exactly as set until you change it:[^rfc2663][^cisco]

| Private IP | Public IP |
|---|---|
| `192.168.1.10` | `203.0.113.7` |

 - **Translates only the IP address**: Static NAT translates at the **[[Layers#3. Network Layer|Network Layer]]** (L3) and never changes the Ports. The device owns a whole Public Address, so replies are told apart by IP alone and the router never needs a Port to find the device[^rfc3022]
 - **This is "Basic NAT"**: translating the IP only is what RFC 3022 calls Basic NAT; NAPT is the version that adds Ports so one Public Address can be shared[^rfc3022]
 - **Bi-directional**: because the mapping is already there, an outside host can start a connection to the Public Address, not just the inside device. RFC 2663 calls this Bi-directional (or Two-Way) NAT. Static NAT is used to publish an inside server (contrast **[[Port Forwarding]]**, which publishes a server using one shared address and a Port)[^rfc2663]

---

## References

[^rfc2663]: [RFC 2663: NAT Terminology and Considerations](https://www.rfc-editor.org/rfc/rfc2663#section-3) — a static binding is a one-to-one mapping kept for the lifetime of NAT operation (§3.1.1), and it is fixed rather than made at session startup (§3.2.1), and Bi-directional (Two-Way) NAT lets sessions be started from the public network as well as the private one (§4.2)
[^cisco]: [Cisco: Configure Network Address Translation](https://www.cisco.com/c/en/us/support/docs/ip/network-address-translation-nat/13772-12.html) — a static translation is statically configured, is placed in the translation table without the need for any traffic, and stays there as long as the configuration is present
[^rfc3022]: [RFC 3022: Traditional IP Network Address Translator](https://www.rfc-editor.org/rfc/rfc3022#section-2.2) — Basic NAT translates the IP address only while NAPT also translates Ports (§2.1–2.2)

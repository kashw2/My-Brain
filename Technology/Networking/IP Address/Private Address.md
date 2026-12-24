Three ranges are reserved for private networks:[^rfc1918]

| Range | Prefix | **[[Address Class\|Class]]** |
|---|---|---|
| `10.0.0.0` to `10.255.255.255` | `10.0.0.0/8` | 1 Class A network |
| `172.16.0.0` to `172.31.255.255` | `172.16.0.0/12` | 16 Class B networks |
| `192.168.0.0` to `192.168.255.255` | `192.168.0.0/16` | 256 Class C networks |

Anyone can use these without asking, so many networks use the same ones at the same time. Because of this, routers on the internet reject routes for them, and don't forward **[[PDU#Packet|Packets]]** to or from them.[^rfc1918]

---

## References

[^rfc1918]: [RFC 1918: Address Allocation for Private Internets](https://www.rfc-editor.org/rfc/rfc1918#section-3) — the three private ranges and which class networks each one covers in pre-CIDR terms, that anyone can use them, and that routers reject routes for them and don't forward Packets to or from them (§3)

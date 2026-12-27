An **Access Port** is a **[[Switch]]** port that belongs to one **[[VLAN]]**. The only exception is a **[[Voice VLAN]]**, which an Access Port can also carry for an IP phone.[^cisco-int]

Frames cross an Access Port without a **[[Trunk|VLAN tag]]**, so the device plugged into it never sees one.[^cisco-int] The switch decides which VLAN a Frame is in from the port it arrived on,[^cisco-int] and only sends it out of ports in that same VLAN.[^cisco-vlan] Devices in different VLANs can't reach each other without a **[[Router]]**.[^cisco-int]

## Example

| Port | Device | VLAN |
| ---- | ------ | ---- |
| 1    | PC     | 10   |
| 2    | Laptop | 10   |
| 3    | Server | 20   |

When the PC sends a Frame to the Laptop:
1. The Frame arrives on port 1, so the switch treats it as VLAN 10.[^cisco-int]
2. The switch only considers ports in VLAN 10, so it sends the Frame out of port 2, still untagged.[^cisco-vlan][^cisco-int]

A **[[Broadcast]]** from the PC is only **[[Flooding|flooded]]** out of port 2. The Server is in VLAN 20, so it never sees it.[^cisco-vlan] If port 3 is moved to VLAN 10, the Broadcast reaches the Server too, and the PC can send Frames straight to it.[^cisco-vlan]

If port 2 is put in VLAN 20 by mistake, the Laptop can't reach the PC, even though both are plugged into the same switch.[^cisco-int]

## Configuration

On a Cisco switch, an Access Port is in VLAN 1 until it's assigned to another one.[^cisco-vlan]

```
interface GigabitEthernet0/2
 switchport mode access
 switchport access vlan 10
```

- `switchport mode access` makes the port an Access Port
- `switchport access vlan 10` puts it in VLAN 10[^cisco-vlan]

---

## References

[^cisco-int]: [Cisco: Catalyst 2960 Configuring Interface Characteristics](https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst2960/software/release/12-2_55_se/configuration/guide/scg_2960/swint.html) — an access port carries the traffic of only one VLAN unless it's set up as a voice VLAN port, its traffic is sent and received with no VLAN tagging, traffic arriving on it is assumed to belong to the port's VLAN, and devices in different VLANs can't communicate without a Layer 3 device
[^cisco-vlan]: [Cisco: Catalyst 2960 Configuring VLANs](https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst2960/software/release/12-2_55_se/configuration/guide/scg_2960/swvlan.html) — unicast, broadcast and multicast packets are forwarded and flooded only to end stations in the same VLAN, the default VLAN for access ports is VLAN 1, and `switchport mode access` and `switchport access vlan` make a port an access port in a VLAN

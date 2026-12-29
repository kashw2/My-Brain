A **VLAN ID** is the number that identifies a **[[VLAN]]**.[^cisco-vlan] It's the 12-bit VID field of the 802.1Q **[[Trunk|VLAN tag]]**, so it has 4096 possible values, from 0 to 4095.[^wiki-dot1q]

0 and 4095 are reserved, so up to 4094 VLANs can be used, numbered 1 to 4094.[^wiki-dot1q]

## Ranges

On a Cisco switch, the IDs are split up like this:[^cisco-vlan]

| VLAN ID   | What it's for                                       |
| --------- | --------------------------------------------------- |
| 0         | Reserved                                            |
| 1         | The default VLAN, can't be deleted                  |
| 2–1001    | Normal range                                        |
| 1002–1005 | Reserved for Token Ring and FDDI, can't be deleted  |
| 1006–4094 | Extended range                                      |
| 4095      | Reserved                                            |

## Example

Switch 1 and Switch 2 are joined by a Trunk. Both have VLAN 10, but with different names:

| Switch   | VLAN ID | Name  |
| -------- | ------- | ----- |
| Switch 1 | 10      | Sales |
| Switch 2 | 10      | Staff |

A Frame from VLAN 10 on Switch 1 crosses the Trunk tagged with VLAN ID 10. The tag only carries the ID, not the name,[^wiki-dot1q] so Switch 2 puts the Frame in its own VLAN 10, "Staff".

## Configuration

```
vlan 10
 name Sales
```

- `vlan 10` creates VLAN 10
- `name Sales` names it. The name is optional: without one, the switch names it `VLAN0010`[^cisco-vlan]

---

## References

[^cisco-vlan]: [Cisco: Catalyst 2960 Configuring VLANs](https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst2960/software/release/12-2_55_se/configuration/guide/scg_2960/swvlan.html) — VLANs are identified by a number, normal-range VLANs are numbered 1 to 1001 and extended-range VLANs 1006 to 4094, VLAN 1 is the default VLAN, VLAN 1 and VLANs 1002 to 1005 are created automatically and can't be removed, 1002 to 1005 are reserved for Token Ring and FDDI VLANs, `vlan` creates a VLAN, and a name is optional, defaulting to the word VLAN followed by the ID with leading zeros
[^wiki-dot1q]: [Wikipedia: IEEE 802.1Q](https://en.wikipedia.org/wiki/IEEE_802.1Q#Frame_format) — the VLAN ID is a 12-bit field in the tag, 0 and 4095 are reserved, up to 4,094 VLANs can be used, and the tag is made of the TPID, PCP, DEI and VID fields

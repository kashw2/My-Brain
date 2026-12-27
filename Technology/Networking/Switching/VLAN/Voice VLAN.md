 A **Voice VLAN** is a second **[[VLAN]]** on an **[[Access Port]]**, used for an IP phone's traffic. The port carries one VLAN for voice and another for data from the device plugged into the phone.[^cisco-voice]

An IP phone has a small switch built in: one port connects to the **[[Switch]]**, and another connects to a PC.[^cisco-voice] This lets one switch port serve both devices.

The voice traffic is kept separate so it can be given priority, because the sound quality of a call can get worse if its data is sent unevenly.[^cisco-voice]

## Example

![[Voice VLAN Example|692]]

| Device   | Plugged into  | Frames it sends | VLAN        |
| -------- | ------------- | --------------- | ----------- |
| IP phone | Switch port 4 | Tagged, VLAN 50 | 50 (voice)  |
| PC       | The phone     | Untagged        | 10 (access) |

- **The phone tags its own Frames** with the voice VLAN, so the switch puts them in VLAN 50. The switch tells the phone which VLAN to use with **CDP**.[^cisco-voice]
- **The PC's Frames are untagged.** They pass through the phone unchanged,[^cisco-voice] and the switch puts them in the port's access VLAN, 10.[^cisco-int]

So unlike a normal Access Port, a port with a Voice VLAN receives tagged Frames from the phone.

A **[[Broadcast]]** from the PC is only flooded to ports in VLAN 10.[^cisco-vlan] It passes through the phone on the way to the switch, but the phone is in VLAN 50, so it doesn't receive it.

## Configuration

```
interface GigabitEthernet0/4
 switchport mode access
 switchport access vlan 10
 switchport voice vlan 50
```

- `switchport mode access` and `switchport access vlan 10` set the port up as a normal Access Port in VLAN 10[^cisco-vlan]
- `switchport voice vlan 50` adds VLAN 50 as its Voice VLAN[^cisco-voice]

---

## References

[^cisco-voice]: [Cisco: Catalyst 2960 Configuring Voice VLAN](https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst2960/software/release/12-2_55_se/configuration/guide/scg_2960/swvoip.html) — an access port with an IP phone can use one VLAN for voice and another for data from the device attached to the phone, the phone has an integrated switch with one port to the switch and one to a PC, the sound quality of a call can deteriorate if data is sent unevenly so the switch supports QoS, the phone can send voice traffic in 802.1Q frames for the voice VLAN, the switch uses CDP to tell the phone how to send voice traffic, untagged traffic from the device attached to the phone passes through it unchanged, and `switchport voice vlan` sets the voice VLAN
[^cisco-int]: [Cisco: Catalyst 2960 Configuring Interface Characteristics](https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst2960/software/release/12-2_55_se/configuration/guide/scg_2960/swint.html) — traffic arriving on an access port is assumed to belong to the port's VLAN
[^cisco-vlan]: [Cisco: Catalyst 2960 Configuring VLANs](https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst2960/software/release/12-2_55_se/configuration/guide/scg_2960/swvlan.html) — packets are flooded only to end stations in the same VLAN, and `switchport mode access` and `switchport access vlan` make a port an access port in a VLAN

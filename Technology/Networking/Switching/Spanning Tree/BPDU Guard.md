**BPDU Guard** shuts a port down as soon as a BPDU arrives on it. It's used on **[[PortFast]]** ports, which should only connect to end devices.[^cisco-portfast]

Only switches send BPDUs, so a port connected to a PC or server should never receive one.[^cisco-portfast] If it does, something like an unauthorised switch has been plugged in, which Cisco calls an invalid configuration.[^cisco-portfast]

When that happens, the switch puts the port into the **error-disabled** state, so it stops forwarding Frames. It stays down until an admin brings it back manually.[^cisco-portfast] This stops a switch plugged into a PortFast port by mistake from creating the loop described in **[[PortFast]]**.[^cisco-portfast]

- `spanning-tree portfast bpduguard default` turns it on, in global config, for every port that's running PortFast[^cisco-portfast]
- `spanning-tree bpduguard enable` turns it on for one port, even one without PortFast[^cisco-portfast]

---
## References

[^cisco-portfast]: [Cisco: Configuring Optional Spanning-Tree Features (Catalyst 9300, IOS XE 16.12)](https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst9300/software/release/16-12/configuration_guide/lyr2/b_1612_lyr2_9300_cg/configuring_optional_spanning_tree_features.html) — enabling PortFast on an interface connected to a switch or hub could prevent spanning tree from detecting and disabling loops; interfaces connected to a single workstation or server should not receive BPDUs, and receiving one on a PortFast port means an invalid configuration such as the connection of an unauthorised device, so BPDU guard puts the port in the error-disabled state and you must manually put it back in service; spanning-tree portfast bpduguard default enables BPDU guard globally and shuts down ports in a PortFast operational state that receive a BPDU, and spanning-tree bpduguard enable turns it on for any port without also enabling PortFast

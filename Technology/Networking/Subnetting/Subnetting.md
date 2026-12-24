## Purpose

**Subnetting** is dividing a network into smaller networks.[^wiki-subnet] Each one is set by a **[[Subnet Mask]]**, and the mask tells you how many addresses the network holds and which **[[Network and Broadcast Addresses]]** an address belongs to.

### Terminology
 - **[[Finding the Block#From a mask|Partial Octet]]**: The mask Octet that isn't `255` or `0`, where the Network Part ends
 - **[[Finding the Block|Block Size]]**: The step between Network Addresses, in the Octet where the Prefix ends
 - **[[Finding the Block|Boundary]]**: Where a network can start: a multiple of its Block Size
 - **[[Finding the Block#From a mask|Magic Number]]**: `256 −` the Partial Octet. It's the Block Size and the step between Network Addresses

---

- [[The nine Octet values]]
- [[Finding the Block]]

---

## References

[^wiki-subnet]: [Wikipedia: Subnet](https://en.wikipedia.org/wiki/Subnet) — dividing a network into two or more networks is called subnetting

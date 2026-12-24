A **Prefix** is a range of IP addresses, written as an address followed by a slash and a number.[^rfc4632] The number is how many leading bits of the address must match, so a bigger number means a smaller, more specific range:
- `/0` covers **every** address
- `/16` covers **65,536** addresses
- `/24` covers **256** addresses
- `/32` covers a **single** address

A Prefix holds 2^(32 − prefix length) addresses, because every bit left over after the cut goes to the **[[IP Address Structure#Network and Host Parts|Host Part]]**.[^rfc4632] For `/24` that's 2⁸ = **256**, and for `/16` it's 2¹⁶ = **65,536**.

For every bit that you add to a prefix you halve the total number of available addresses in the prefix. This also works for the inverse, for every bit that you take away, you double your total number of available addresses in your prefix.[^rfc4632]

---

## References

[^rfc4632]: [RFC 4632: Classless Inter-domain Routing (CIDR)](https://www.rfc-editor.org/rfc/rfc4632#section-3.1) — Prefix notation is an address, a slash, and the number of network bits, and the number of addresses per prefix length (§3.1)

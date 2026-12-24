The `1`s fill from the left with no gaps, so each Octet can only be one of nine values:

| `1`s  | 0   | 1     | 2     | 3     | 4     | 5     | 6     | 7     | 8     |
| ----- | --- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- |
| Octet | `0` | `128` | `192` | `224` | `240` | `248` | `252` | `254` | `255` |

## Calculating instead of memorising

It all comes from one formula, where `0`s is the number of `0` bits in the Octet:

**Octet value = 256 − 2^(`0`s)** — and that same **2^(`0`s)** is how many addresses the network holds when the mask splits the last Octet.

| To find…                  | Use                    | Example                                   |
| ------------------------- | ---------------------- | ----------------------------------------- |
| Octet value from the `1`s | 256 − 2^(`0`s)         | 3 `1`s → 5 `0`s → 256 − 2⁵ = `224`        |
| `1`s from an Octet value  | 256 − value = 2^(`0`s) | `240` → 256 − 240 = 2⁴ → 4 `0`s, 4 `1`s   |
| Addresses in the network  | 2^(`0`s)               | `192` → 256 − 192 = 2⁶ = **64** (a `/26`) |

**Example** — `255.255.255.224`: 256 − 224 = **32** = 2⁵, so 5 `0`s and 3 `1`s. The three `1`s extend the Prefix to `/27` (24 + 3), and the 2⁵ = **32** addresses per network match the **[[Prefix]]** count 2^(32 − 27) = 2⁵ = **32**.

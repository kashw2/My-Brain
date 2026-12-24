Open System Interconnect Model
## Purpose

The OSI model's purpose is to distinguish between roles and responsibilities in computer network communication. It provides a hierarchical approach to understanding of the [[Networking|networking]] stack

![[OSI Layers]]

### Terminology
 - **[[PDU#Bit|Bit]]**: A representation of data/information in its lowest form
 - **[[PDU#Network Frame|Frame]]**: A wrapper around a **[[PDU#Packet|Packet]]**
 - **[[PDU#Packet|Packet]]**: A wrapper around a **[[PDU#Segment|Segment]]**
 - **[[PDU#Segment|Segment]]**: A wrapper around chunks of **[[PDU#Data|application data]]**
 - **[[PDU#Data|Data]]**: The information an application sends, before any network headers are added
 - **[[PDU|PDU (Protocol Data Unit)]]**: A way of representing individual layer units such as those in [[#PDU Hierarchy|Hierarchy]]  ^d95b46
 - **[[Encapsulation]]**: The process of each layer wrapping the **[[#^d95b46|PDU]]** from the layer above with its own header

### PDU Hierarchy
From lowest to highest on the [[Layers|Structure]][^wiki-pdu]
- Bit
- Frame
- Packet
- Segment
- Data

When sending, **[[Encapsulation]]** builds these in reverse order (Data → Bit). When receiving, **[[Encapsulation#Decapsulation|Decapsulation]]** unwraps them in the order listed (Bit → Data).

---

- [[Layers]]
- [[PDU]]
- [[Encapsulation]]

---

## References

[^wiki-pdu]: [Wikipedia: Protocol data unit](https://en.wikipedia.org/wiki/Protocol_data_unit) — the PDU names bit, frame, packet and segment

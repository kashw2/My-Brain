The OSI Model separates networking into 7 distinct layers.[^wiki-osi]

In most cases, Layer 4 to Layer 7 are collapsed into a single layer (Layer 7) and known colloquially as the Application Layer.

## 1. Physical Layer

The **Physical Layer** represents the transport of individual bits over a physical medium (such as copper, fiber, radio) on a network.

The **[[OSI Model#^d95b46|PDU]]** for this layer is the [[PDU#Bit|Bit]]. It is not aware of anything else

## 2. Data Link Layer

The **Data Link Layer** is responsible for organisation of individual bits (as the [[#1. Physical Layer]] would see them) into [[PDU#Network Frame|Network Frames]].

The MAC header lives at this Layer

The **[[OSI Model#^d95b46|PDU]]** for this layer is the **[[PDU#Network Frame|Frame]]**
## 3. Network Layer

The **Network Layer** is responsible for [[Routing|routing]] packets between networks. The **Packet** specifically does not exist as a concept below this layer.

The **[[OSI Model#^d95b46|PDU]]** for this layer is the **[[PDU#Packet|Packet]]**

## 4. Transport Layer

The **Transport Layer** implements various lower level transport protocols such as TCP and UDP. It is responsible the transport of data via **Segments** from a source to an application on the host via an address and a port.

The **[[OSI Model#^d95b46|PDU]]** for this layer is the **[[PDU#Segment|Segment]]**

## 5. Session Layer

## 6. Presentation Layer

## 7. Application Layer

The **Application Layer** operates with higher level client networking protocols such as HTTP, HTTPS, FTP, SMTP, SSH.

The responsibility of this layer is to provide data for the lower layers.

The **[[OSI Model#^d95b46|PDU]]** for this layer is **[[PDU#Data|Data]]**

---

## References

[^wiki-osi]: [Wikipedia: OSI model](https://en.wikipedia.org/wiki/OSI_model) — the seven layers and what each one does, including encryption at the Presentation Layer in the OSI Layers diagram

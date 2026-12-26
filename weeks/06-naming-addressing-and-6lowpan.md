# Week 6 — Naming, Addressing & 6LoWPAN

> Mon Oct 19 (theory) · Thu Oct 22 (practice) · Syllabus focus: *Data names, IPv6 adaptation, compression, fragmentation, CoAP/MQTT-SN*

**Previous:** [Week 5](05-mac-ii-scheduled-and-hybrid.md) · **Next:** [Week 7](07-routing-i-collection-and-rpl.md)

## Reading
- [Week 6 slides — self-study edition](../resources/2026-2027-fall/Week_6_WSN_Naming_Addressing_6LoWPAN_Self_Study.pptx) (midterm: lecture slides 1–31; final: Neighbor Discovery onward)
- [Final exam guide — Week 6, part 2](../resources/2026-2027-fall/WSN-Final-Exam-Guide.html)
- [Karl & Willig — Ch. 7 (naming and addressing)](../resources/books/karl-willig-protocols-and-architectures-for-wireless-sensor-networks.pdf#page=208)

## Lab — Follow One Reading (6LoWPAN assignment)
[Instructor's assignment page](https://manolya.github.io/wsnipv6assignment/) · snapshot:
[Week_6_6LoWPAN_Assignment.html](../resources/2026-2027-fall/Week_6_6LoWPAN_Assignment.html). Due Dec 1.

Build a multi-hop CoAP network of five Sky motes in Cooja (Contiki 3.0), capture it, and
explain one reading with your own packets. Payload, hop count, block size and scenario card
come from your student number.

| Part | Points | What you show |
|---|---|---|
| Identity map | 10 | five identifiers of one sensor, and which survive a parent change or a hardware swap |
| E1 — hop by hop | 15 | which addresses change per hop; Hop Limit |
| E2 — decode IPHC | 15 | the two IPHC bytes and UDP NHC, by hand |
| E3 — fragmentation | 20 | predicted fragment count against the capture |
| E4 — separate response | 10 | Message ID vs Token |
| E5 — Block-Wise | 10 | Block2 against 6LoWPAN fragments |
| Scenario card | 10 | CoAP or MQTT-SN, argued |
| Clarity and timing | 10 | video of at most 10 minutes |
| Bonus — loss | +5 | observed success rate against `p^N` |

Hand in the video, two captures (`_B.pcap` for E1–E4, `_A.pcap` for E5) and the worksheet PDF.

## Key concepts
**Compression and fragmentation**
- IPv6 + UDP = 40 + 8 = 48 bytes; best case 2 + 4 = 6 bytes, an 87.5% saving.
- `F₁ = M − 4`, `Fₙ = M − 5`, `N = 1 + ⌈(L − F₁) / Fₙ⌉` when `L > M`; the datagram arrives with `p^N`.

**Neighbor Discovery (final)**
- Classic ND relies on multicast, which is expensive and unreliable when nodes sleep. 6LoWPAN ND replaces it with unicast registration.
- 6LN → 6LR: NS with EARO; 6LR → 6LBR: DAR; 6LBR → 6LR: DAC; 6LR → 6LN: NA with the status. Registrations carry a lifetime.

**CoAP (final)**
- Message ID matches an ACK and finds duplicates; Token matches a response to its request, also in a separate response.
- CON is retransmitted: `T₀` random in [2, 3] s, doubling, at most 4 retries. NON needs no ACK but can still get a response.
- Code byte = class × 32 + detail (2.05 → 69). Block size = `2^(SZX+4)`; Block1 is a request body, Block2 a response body.
- DTLS protects the channel and ends at a proxy; OSCORE protects the message and survives it.

**MQTT-SN (final)**
- A 2-byte Topic ID replaces the topic string and is valid only in its gateway session or predefined configuration.
- Messages per publication: QoS 0 → 1, QoS 1 → 2, QoS 2 → 4.
- Sleeping client: DISCONNECT with a duration, the gateway buffers, PINGREQ on waking.
- Reading or configuring individual devices → CoAP; event streams to many consumers or long-sleeping clients → MQTT-SN.

## Checklist
- [ ] Theory lecture attended (Monday)
- [ ] Practice session attended or video submitted (Thursday)
- [ ] Slides read
- [ ] Lab done

---

This file is the shared plan — improve it if the course changes, but keep it general.
Personal notes go below, one `## Notes — <Name> (<term>)` section per person.

## Notes — Efe (2026-2027 Fall)

### Lecture
<!-- What was actually covered, and what the lecturer emphasised. -->

### Lab
<!-- What you built in Cooja, what you measured, what it means. -->

### Questions
<!-- Unclear things. Ask, then answer them here. -->

### Exam-worthy
<!-- Definitions, trade-offs, protocol steps, pitfalls. -->

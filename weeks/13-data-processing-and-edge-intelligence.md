# Week 13 — Data Processing & Edge Intelligence

> Mon Dec 7 (theory) · Thu Dec 10 (practice) · Syllabus focus: *Aggregation, compression, anomaly detection, edge decisions*

**Previous:** [Week 12](12-secure-wsn-protocols.md) · **Next:** [Week 14](14-integration-and-project-demo.md)

## Reading
- Slides: add when shared on Teams
- [Karl & Willig — Ch. 12 (data-centric networking)](../resources/books/karl-willig-protocols-and-architectures-for-wireless-sensor-networks.pdf#page=358)
- [Karl & Willig — Ch. 12.3 (data aggregation)](../resources/books/karl-willig-protocols-and-architectures-for-wireless-sensor-networks.pdf#page=368)

## In-network processing (taught in Fall 2026-2027)
The instructor's material numbers this topic week 10. Sources:
[weeks 9–10 slides, self-study edition](../resources/2026-2027-fall/WSN_Weeks9-10_Coverage_InNetwork_Processing_Self_Study.pptx) (slides 32–50) and the
[final exam guide](../resources/2026-2027-fall/WSN-Final-Exam-Guide.html).

- One bit over one hop costs about 435 nJ, roughly 310 MSP430 instructions. With a duty-cycled MAC the cost is per **packet**, not per byte.
- Raw collection costs the sum of node depths; TAG costs one transmission per node per epoch.
- An aggregate is a partial state record (PSR) plus `i` (initialise), `f` (merge) and `e` (evaluate). AVG carries ⟨sum, count⟩: averages of averages are wrong.
- Distributive (COUNT, SUM, MIN, MAX) and algebraic (AVG, VARIANCE) aggregates save fully; holistic ones (MEDIAN) save nothing.
- COUNT and SUM are duplicate-sensitive, MIN and MAX are not. One lost PSR loses a whole subtree.
- Compression saves energy when it removes packets, not when it trims bytes inside one.
- Event detection: threshold with hysteresis, persistence, CUSUM `S_t = max(0, S_(t−1) + x_t − μ₀ − κ)`, k-of-n voting. All trade delay against false alarms.
- 2-of-3 voting: `P_FA = 3p²(1 − p) + p³`.
- TensorFlow Lite Micro needs a 32-bit platform, so the Sky mote cannot run it.

## Lab — Lab 10: RAW, BATCH and AVG
Same network as [Lab 9](08-routing-ii-robustness-and-mobility.md), 30 simulated minutes per mode.

| Mode | Sends | Packets/min | Payload |
|---|---|---|---|
| RAW | each 10 s sample | 6 | 2 B |
| BATCH | 6 samples in one packet | 1 | 12 B |
| AVG | mean, min, max, count | 1 | 7 B |

Expect RAW clearly highest and BATCH ≈ AVG: packets, not bytes, drive energy.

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

# Week 7 — Routing I: Collection & RPL

> Mon Oct 26 (theory) · Thu Oct 29 (practice) — Oct 29 is Cumhuriyet Bayramı · Syllabus focus: *Collection trees, ETX, DODAGs, Trickle, storing vs. non-storing*

**Previous:** [Week 6](06-naming-addressing-and-6lowpan.md) · **Next:** [Week 8](08-routing-ii-robustness-and-mobility.md)

## Reading
- [Week 7 slides — self-study edition](../resources/2026-2027-fall/Week_7_WSN_Routing_I_Collection_RPL_Self_Study.pptx) (worked MRHOF and Trickle practice, one-page formula sheet, self-check with answers)
- [Final exam guide — Week 7](../resources/2026-2027-fall/WSN-Final-Exam-Guide.html)
- [Karl & Willig — Ch. 11.1-11.3 (forwarding, routing, energy-efficient unicast)](../resources/books/karl-willig-protocols-and-architectures-for-wireless-sensor-networks.pdf#page=316)
- [Dargie & Poellabauer — Ch. 7 (network layer)](../resources/books/dargie-poellabauer-fundamentals-of-wireless-sensor-networks.pdf#page=183)

## Lab
- Cooja lab: add when shared

## Key concepts
- `ETX = 1 / (d_f × d_r)`; path ETX is the **sum** of link values. It measures transmission effort, not signal strength or delay.
- A metric scores candidates, a constraint filters them: filter first, then compare.
- Rank is an ordering, not a hop count. A parent must have **strictly lower** Rank, which prevents loops. `DAGRank = ⌊Rank / 256⌋` by default.
- OF0 picks the best legal Rank; MRHOF minimises an additive metric with hysteresis: switch only if the gain exceeds the threshold (RFC 6719: 1.5 ETX).
- DIO builds upward routes, DAO builds downward routes, DIS asks for a DIO now, a No-Path DAO withdraws a route.
- Trickle: `t` in [I/2, I), send only if `c < k`, double `I` every interval whether or not you sent, reset to Imin on an inconsistency.
- Storing keeps routes in every router (RAM pressure near the root); non-storing keeps them at the root and adds a Source Routing Header that grows with depth.
- Local repair switches parent; global repair increments the DODAG Version and makes everyone rebuild.
- Parent churn comes from tiny metric differences. Fix it with more hysteresis and a smoother ETX.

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

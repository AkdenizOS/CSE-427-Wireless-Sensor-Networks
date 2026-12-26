# Week 8 — Routing II: Robustness & Mobility

> Mon Nov 2 (theory) · Thu Nov 5 (practice) · Syllabus focus: *Repair, multipath, mobility, opportunistic forwarding*

**Previous:** [Week 7](07-routing-i-collection-and-rpl.md) · **Next:** [Week 9](09-transport-and-reliability.md)

## Reading
- Slides: add when shared on Teams
- [Karl & Willig — Ch. 10 (topology control)](../resources/books/karl-willig-protocols-and-architectures-for-wireless-sensor-networks.pdf#page=278)
- [Karl & Willig — Ch. 11.5 (geographic routing)](../resources/books/karl-willig-protocols-and-architectures-for-wireless-sensor-networks.pdf#page=343)
- [Karl & Willig — Ch. 11.6 (mobile nodes)](../resources/books/karl-willig-protocols-and-architectures-for-wireless-sensor-networks.pdf#page=355)

## Coverage and topology control (taught in Fall 2026-2027)
The lecture deck numbers this topic week 8, its self-study edition week 9. Sources:
[weeks 9–10 slides, self-study edition](../resources/2026-2027-fall/WSN_Weeks9-10_Coverage_InNetwork_Processing_Self_Study.pptx) (slides 3–31) and the
[final exam guide](../resources/2026-2027-fall/WSN-Final-Exam-Guide.html).

- Coverage depends on the sensing range Rs, connectivity on the communication range Rc. Full coverage of a convex area implies connectivity only if `Rc ≥ 2Rs`.
- Coverage types: area, point/target, barrier, sweep. k-coverage is sensing redundancy at a point; k-connectivity is path redundancy in the graph.
- Random deployment: `μ = λπRs²`, `P(covered) = 1 − e^(−μ)`; 99% needs μ = 4.61. A random drop needs about 4× the nodes of a triangular lattice (spacing `√3·Rs`).
- Before a node sleeps, check coverage **and** sink reachability: it may be an articulation point.
- Schedulers: random, PEAS (no location), sponsored area, OGDC and CCP (need location, waste least).
- Link budget: `Pt ≥ S_rx + M_fade + PL(d)`, `PL(d) = PL(d₀) + 10 n log₁₀(d/d₀)`. On the CC2420 receiving (226 nJ/bit) costs more than sending at 0 dBm (209 nJ/bit).
- LEACH: `T(n) = p / (1 − p (r mod 1/p))` for nodes in G; each node is head once per `1/p` rounds. LEACH-C, HEED, TEEN/APTEEN and PEGASIS each fix one weakness.

## Lab — Lab 9: TX power versus connectivity and energy
25 Sky motes in 100 m × 100 m, Rime collect, Powertrace every 10 s, 15 simulated minutes per
run at PA_LEVEL 31, 23, 15, 11, 7 and 3. Record originators seen at the sink, PDR, mean hops
and energy per node.

Pitfalls:
- Use the TX current of each PA_LEVEL, not one fixed value.
- Powertrace counters are cumulative: compare deltas over equal windows.
- Cooja's UDGM scales range linearly (`50 m × PA_LEVEL / 31`); real hardware does not.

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

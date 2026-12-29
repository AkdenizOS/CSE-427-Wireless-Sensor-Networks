# CSE 427 — Wireless Sensor Networks

Akdeniz University, Faculty of Engineering, Computer Engineering (English)
4th year elective · Fall 2026-2027

**Instructor:** Manolya Atalay · Course communication on Microsoft Teams
**Schedule:** Monday theory · Thursday practice (lab)

## Grading

| Component | Weight | What goes in |
|-----------|--------|--------------|
| Assignments | 10% | average of assignments 1–4 |
| Attendance | 10% | classes attended, measured against 10 (12 took place) |
| Midterm | **40%** | midterm + 0.2 × assignments |
| Final | **40%** | 0.8 × (final + bonus) + 0.2 × assignment 5 ([6LoWPAN](resources/2026-2027-fall/Week_6_6LoWPAN_Assignment.html)) |

Source: the instructor's December 2026 announcements and grade sheet; the term had five assignments. Midterm points above
100 carry over to the final as bonus.

**Practice attendance by video.** If you cannot attend the Thursday session, you may
submit a video of your work instead; depending on its quality and completeness you may
not get full attendance credit. The video must:
- be at least **10 minutes** long;
- show the full screen of your work and explain **how you completed the task and why
  you obtained your results** — an essay in video form;
- have you speaking **English** clearly and understandably;
- show you in the video.

No additional document or written report is required.

**Lab submissions inside the midterm.** The week 3 lab submission is worth 20 points and
the week 4 lab submission 15 points plus a 5-point bonus, all counted toward the midterm.
Late submissions are not accepted: points not earned this way have to be made up on the
midterm paper, and a missing submission also costs that week's lab attendance unless you
were present in class.

Attendance in week 1 is not mandatory. Get any work or internship permissions before
Monday, **September 21** — regular attendance applies from that date.

## Weekly plan

The syllabus is in the [week 1 slides](resources/2026-2027-fall/Week_1_WSN_Introduction_Hardware_Anatomy.pptm).
The table is what was taught in Fall 2026-2027.

| Week | Topic | Slides | Lab lessons (Turkish) |
|---|-------|--------|------|
| 1 | Introduction & Hardware Anatomy | [slides](resources/2026-2027-fall/Week_1_WSN_Introduction_Hardware_Anatomy.pptm) | [mote anatomy](https://akdenizos.org/lec/cse-427/?konu=intro-hardware) |
| 2 | Radio & Physical Layer | [slides](resources/2026-2027-fall/Week_2_WSN_Radio_PHY_60slides_Contiki3.pptx) | [link budget](https://akdenizos.org/lec/cse-427/?konu=radio-propagation) · [RSSI, LQI, PRR](https://akdenizos.org/lec/cse-427/?konu=link-metrics-802154) |
| 3 | Energy | [slides](resources/2026-2027-fall/Week_3_WSN_Energy_60slides_InstantContiki3_Cooja.pptx) | [energy accounting](https://akdenizos.org/lec/cse-427/?konu=energy-accounting) · [battery lifetime](https://akdenizos.org/lec/cse-427/?konu=battery-lifetime-harvesting) |
| 4 | MAC I: Contention-Based | [slides](resources/2026-2027-fall/Week_4_WSN_MAC_I_Contention_theo.pptx) | [CSMA/CA](https://akdenizos.org/lec/cse-427/?konu=mac-contention-hidden-exposed) · [duty-cycled MACs](https://akdenizos.org/lec/cse-427/?konu=lpl-mac-protocols) |
| 5 | MAC II: Scheduled & Hybrid | [slides](resources/2026-2027-fall/Week_5_WSN_MAC_II_Self_Study.pptx) | [TDMA](https://akdenizos.org/lec/cse-427/?konu=tdma-scheduling) · [TSCH](https://akdenizos.org/lec/cse-427/?konu=tsch-6tisch-industrial) |
| 6 | Naming, Addressing & 6LoWPAN | [slides](resources/2026-2027-fall/Week_6_WSN_Naming_Addressing_6LoWPAN_Self_Study.pptx) | [6LoWPAN](https://akdenizos.org/lec/cse-427/?konu=naming-6lowpan) · [ND, CoAP, MQTT-SN](https://akdenizos.org/lec/cse-427/?konu=nd-coap-mqttsn) |
| 7 | Routing I: Collection & RPL | [slides](resources/2026-2027-fall/Week_7_WSN_Routing_I_Collection_RPL_Self_Study.pptx) | [ETX and RPL](https://akdenizos.org/lec/cse-427/?konu=collection-rpl) |
| 8–10 | Coverage & Topology Control, In-Network Processing | [slides](resources/2026-2027-fall/WSN_Weeks9-10_Coverage_InNetwork_Processing_Self_Study.pptx) | [coverage](https://akdenizos.org/lec/cse-427/?konu=coverage-topology) · [in-network processing](https://akdenizos.org/lec/cse-427/?konu=in-network-processing) |

Workflow every week: **theory → simulation → evidence** — name the mechanism, build a
controlled case in Cooja, measure logs/packets/timing, explain what changed and why.

## Lab environment

**Instant Contiki 3.0** VM in **VMware**, simulator **Cooja**, reference mote **Sky**.
Old Contiki 3.0 commands and paths are the source of truth for labs (not Contiki-NG).
Details in [course-info.md](course-info.md#lab-environment).

## Layout

```
README.md        This page
course-info.md   Syllabus, textbooks, lab environment, glossary
lessons/         Interactive lessons (course.json + search.json at root) of akdenizos.org/lec/cse-427
assignments/     <term>-<you>/weekN/: simulations, code, results and notes
exams/           Midterm and final: papers, patterns, preparation
resources/       books/ (two WSN textbooks); resources/<term>/ for slides and handouts the instructor issued that term
```

## Who changes what

| What | Who edits it | When |
|------|-------------|------|
| `course-info.md`, `exams/README.md` | **anyone** | When you learn something durable: an exam pattern, a lab trick. |
| `assignments/<term>-<you>/` | **only you** | Your lab results and notes, Cooja simulations (`.csc`), code. |
| `resources/<term>/` | **anyone in that term** | Slides and handouts the instructor shared on Teams that term. |
| `exams/` | **anyone** | When you get hold of a paper — blank or answered. Put the writer's surname in the filename. |

Two students in different years never touch the same file except to improve the
shared pages — which is the point.

## Terms

| Term | Instructor | Schedule | Midterm | Final | Notes |
|------|-----------|----------|---------|-------|-------|
| Fall 2026-2027 | Manolya Atalay | Mon theory · Thu practice | 4 Nov 2026 · [study guide](https://manolya.github.io/WSNMidtermStudyGuide/) | 28 Dec 2026 · [study guide](https://manolya.github.io/CSE427_Final_Exam_Guide/index.html) | [Efe](assignments/2026-2027-fall-efe/) |

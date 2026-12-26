# Week 1 — Efe

Submitted on Teams as a link to a personal lab page with the video.

| File | What it is |
|------|-----------|
| `Week1-Hello.csc` | 3 Sky motes running `examples/hello-world` |
| `Week1-Broadcast.csc` | 3 Sky motes running `examples/rime/example-broadcast.c`, UDGM |

Open a `.csc` in Cooja with File → Open simulation; firmware paths assume Instant Contiki
with Contiki in `/home/user/contiki`.

## Results

- Setup: Windows 11 host, VMware Workstation Pro 26H1, Instant Contiki 3.0 (Ubuntu 14.04 i686) with 4 GB RAM / 2 vCPU / NAT. The image's 1 GB is too little for Cooja (Java) plus MSPSim emulating every mote.
- Sky mote was missing: empty MSPSim submodule, and the guest cannot reach GitHub. Fixed by copying MSPSim at the pinned commit into `tools/mspsim` and running `ant jar`.
- `Week1-Hello`: 3 Sky motes running hello-world. Boot log (`Rime started…`, `nullsec CSMA ContikiMAC`) then `Hello, world` once — proves compiler + MSPSim + Cooja, no radio traffic.
- `Week1-Broadcast`: 3 Sky motes running `example-broadcast.c` in UDGM. Every `broadcast message sent` is followed by `received from X.0: 'Hello'` on the other two.
  - Radio messages shows entries like `11418+36`: the same frame sent 36 times — ContikiMAC repeats a broadcast for a whole wake-up interval. Payload `48 65 6C 6C 6F` = "Hello".
  - Timeline: short periodic channel checks (8 Hz) on every mote, a long transmit burst only on the sender.
  - Dragging a mote out of the green circle cuts it off completely; back inside, reception returns at once. UDGM has no transitional region.

## Exam-worthy

- Six WSN constraints: energy, memory/CPU, lossy and asymmetric links, dynamic topology, scale/density, reliability/timing/security. Improving one usually hurts another.
- Sky/TelosB = MSP430 MCU + CC2420 radio (IEEE 802.15.4, 2.4 GHz). Mote anatomy: sensor → ADC → MCU → radio → antenna, plus memory and power; radio and power decide lifetime.
- Radio states: TX, RX, idle, sleep. Idle listening costs energy even with no packets → duty cycling. Duty cycle = fraction of time the radio is on.
- Contiki 3.0 is event-driven; processes are protothreads (blocking-looking code, no per-process stack). `etimer` + `PROCESS_WAIT_EVENT_UNTIL` = sleep instead of busy waiting.
- Boot line `nullsec CSMA ContikiMAC`: no link security · CSMA MAC (listen before send) · ContikiMAC RDC (radio mostly off).
- Broadcast has no ACK — the sender never learns whether anyone received it. Unicast is acknowledged.
- Transmission range = packet can be received; interference range = cannot be decoded but can corrupt other receptions (root of the hidden-terminal problem, week 4).
- MSPSim **emulates** the real MCU/radio instruction by instruction; Cooja **simulates** the radio environment (UDGM is an approximation). Don't overclaim real-world range from a Cooja parameter.
- Cross-compilation: `msp430-gcc` builds on the VM for a different CPU (the mote).

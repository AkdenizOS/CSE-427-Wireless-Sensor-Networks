# Week 2 — Efe

Submitted on Teams as a link to a personal lab page with the video.

| File | What it is |
|------|-----------|
| `week2-radio/sender.c` | Broadcasts a sequence number every second (lab deck code) |
| `week2-radio/receiver.c` | Prints `RX seq / RSSI / LQI` for every received packet (lab deck code) |
| `week2-radio/Makefile` | Lab deck Makefile plus `CONTIKI_WITH_RIME = 1` |
| `week2-radio/Week2-Radio.csc` | The simulation as recorded: UDGM 20 m / 40 m, RX ratio 0.6 |

Copy `week2-radio/` to `~/contiki/examples/` in the VM.

## Results

Setup: 1 Sky sender + 1 Sky receiver, Rime broadcast every second, UDGM with TX range 20 m / interference 40 m, speed 100%.

| Experiment | Distance | Sent | Received | RSSI printed | RSSI real | LQI |
|---|---|---|---|---|---|---|
| B close | ≈ 4 m | 20 | 20 | −71 dBm | −26 dBm | 37 |
| B medium | ≈ 10 m | 20 | 20 | −98 dBm | −53 dBm | 37 |
| B far | ≈ 15 m | 20 | 20 | −117 dBm | −72 dBm | 37 |
| C outside range | > 20 m | 15 | 0 | — | — | — |
| D RX ratio 60% | ≈ 10 m | 20 | 20 | −99 dBm | −54 dBm | 37 |

- RSSI falls linearly with distance (UDGM: `−10 − 85 × d/range` dBm); delivery inside the range stays at 100%.
- Crossing the boundary: 15 consecutive packets lost (seq 493–507), reception back immediately inside. No transitional region in UDGM.
- RX ratio 60% at ≈ 10 m: Cooja showed 89.2%, and none of 70 packets was lost (PRR = 1.00) — distance scaling plus ContikiMAC's repeated broadcasts.
- Not measured: the receiver at the very edge with RX 60%, where loss becomes visible.

## Exam-worthy

- dBm = absolute power relative to 1 mW (0 dBm = 1 mW, −60 dBm stronger than −90 dBm); dB = ratio. +3 dB ≈ ×2, +10 dB = ×10. A path loss is in dB, never dBm.
- Link budget: `P_r = P_t + G_t + G_r − PL − L_s`. Log-distance: `PL(d) = PL(d₀) + 10·n·log10(d/d₀)`, n = 2 in free space, larger indoors.
- Path loss (average, distance) vs shadowing (obstacles, slow) vs fading (multipath, fast). λ ≈ 12.5 cm at 2.4 GHz.
- RSSI = strength of a received packet; LQI = decode quality of a received frame (radio-specific); PRR = received / sent over a window, needs sequence numbers. RSSI and LQI exist only for packets that arrived — only PRR sees losses.
- Strong RSSI + low PRR → collision/interference. High LQI + low PRR → lost packets are invisible to LQI.
- Link regions: connected / transitional / disconnected; transitional links cost the most (retransmissions, route flapping). Hysteresis: add at PRR > 0.8, drop at < 0.5.
- Asymmetry: exchange success = PRR_forward × PRR_reverse (0.90 × 0.50 = 0.45).
- 802.15.4 2.4 GHz: channels 11–26, 5 MHz spacing, 250 kb/s, 4 bits → 1 symbol → 32 chips, O-QPSK + DSSS; PPDU = preamble 4 B, SFD 1 B, PHR 1 B, PSDU ≤ 127 B. 802.15.4 ≠ Zigbee.
- Rime channel (software ID) ≠ radio channel.
- Simulation result = code + topology + radio model; never report a result without the radio medium, and do not read real range off a Cooja parameter.

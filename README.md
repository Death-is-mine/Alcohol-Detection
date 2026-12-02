# IAMC Problem Statement 7 — Alcohol Detection System


ESP32 + MQ-3 alcohol detection system with an I2C LCD, LEDs, buzzer and a
fail-safe relay. Built for the IAMC evaluation; simulation-verified in
Wokwi. **Not yet tested on real hardware.**




<video src="https://github.com/user-attachments/assets/b64c7515-185b-489f-a044-7a369ffbc8ef" controls></video>


Demo video (108 s) — press play to watch the system run through SAFE, WARNING, DANGER and FAULT.






- **Live simulation:** https://wokwi.com/projects/481328204846969857
- **Full report (points 1–5):** [`docs/IAMC-PS7-Alcohol-Detection-System.pdf`](docs/IAMC-PS7-Alcohol-Detection-System.pdf)
- **Demo video (108 s):** [`video/IAMC-PS7-Alcohol-Detection-Demo.mp4`](video/IAMC-PS7-Alcohol-Detection-Demo.mp4)


## How it works


The MQ-3 sensor output goes through a 10k/15k divider into GPIO34. The
firmware calibrates a clean-air baseline R0, then reports an alcohol index
AI = R0/Rs (indicative only — **not** a legal BAC reading):


| State | AI | Indication |
|---|---|---|
| SAFE | < 2.0 | Green LED, relay released |
| WARNING | 2.0 – 4.0 | Red LED + buzzer |
| DANGER | ≥ 4.0 | Red LED + buzzer, relay locked |
| FAULT | sensor out of range | Latching E1, relay locked |


State machine: WARMUP → CALIBRATING → READY → SAMPLING → SAFE / WARNING /
DANGER / FAULT. The relay is **locked by default** and is released only in
SAFE, through a single `changeState` gate.


## Wokwi-verified results (measured, 22 Nov 2026)


| State | Pot slider | Sensor mV | Peak AI |
|---|---|---|---|
| SAFE | 10 | 176 | 1.00 |
| WARNING | 65 | 361 | 2.19 |
| DANGER | 145 | 630 | 4.20 |
| FAULT E1 | 1023 | 3171 | — |


Calibration R0 = 178,208 Ω (serial `# R0=178208`); 177,500 Ω is the clean-air Rs at 176 mV, not R0. Screenshots of every state are in
[`screenshots/`](screenshots/). The buzzer tone was **not** verified by ear
(browser audio limit). `test_log.csv` is empty (header only), so the
thresholds are uncalibrated defaults.


## Fixes from real-life testing (2 Dec 2026)

Real-life scenario testing with ChatGPT and Claude (12 situations: 1 pass / 7 fail / 4 cannot-verify) found three root faults. All three are fixed in `firmware/` and covered by host tests:

- **High-side fault can now fire on hardware** — `FAULT_HIGH_MV` 3150 → 2900 mV. The old limit sat above the 3000 mV hardware rail (10k/15k divider), so a shorted sensor could never trip E1 on a real board.
- **Retest only once the air has cleared** — a result cooldown (30/60 s) now ends only when AI has also settled back below 1.2. A driver who keeps blowing alcohol, or a saturated sensor, can no longer retest on a timer alone.
- **Recalibration is service-only and bounded** — a 10 s button hold in READY (a 3–10 s hold does nothing; the LCD counts the hold up). The new R0 is accepted only if it is within ±50 % of the R0 stored in flash, otherwise the attempt is rejected (3 rejections → FAULT E2). A sensor replacement needs the stored R0 cleared (reflash).

Host tests re-run 2 Dec 2026: ALL TESTS PASSED (0 failures, 25 checks). The Wokwi project has not yet been re-run with the revised code; the full report (`docs/`) is updated to the 2 Dec revision.

## Repo layout


- `firmware/` — `sketch.ino`, `config.h`, `sensor.h` (Arduino/ESP32)
- `wokwi/` — `diagram.json`, `libraries.txt` (open in Wokwi to simulate)
- `pcb/` — `gerber.zip` (RS-274X Gerbers + drill), `VERIFICATION.md`,
  `PCB_GUIDE.md`
- `docs/` — full PDF report
- `video/` — demo video
- `screenshots/` — Wokwi state captures
- `tests/test_main.cpp` — host unit tests (g++, all passed — 25 checks after the 2 Dec fixes)
- `analyze_log.py`, `test_log.csv` — log analysis (log currently empty)


## PCB


80×60 mm, 2 layers, hand-built Gerbers (Python generator, **not KiCad**).
Self-checked: 0 clearance violations at 0.20 mm, every routed net a single

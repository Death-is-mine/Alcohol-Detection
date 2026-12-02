# Alcohol Detection System (IAMC Problem Statement 7)

ESP32 + MQ-3 breath-alcohol **screening** prototype with an ignition-interlock relay.
The output is an indicative alcohol index (AI = R0/Rs), **not** a legal blood-alcohol (BAC) reading.
An MQ-3 reacts to other vapours and drifts with temperature and humidity.

## Run it in Wokwi (points 4 and 5)
1. wokwi.com > New Project > **ESP32**. Open the `diagram.json` tab and paste `diagram.json` from this repo.
2. Create files `config.h` and `sensor.h` (new file button) and paste them. Replace `sketch.ino` with the one here.
3. Add the library in the Library Manager: **LiquidCrystal I2C** (same as `libraries.txt`).
4. Check the wiring on screen against the pin table in `config.h`. If a wire shows a pin-name error, re-drag that wire in the editor.
5. Start the simulation. **Set the slider to 10** (clean air). The Serial Monitor `raw_mV` column should read about 176. Slider 0 reads about 142 mV, above the 10 mV low-fault limit, so it does NOT trip a fault; only the maximum end (1023, about 3171 mV) trips FAULT E1.

| Demo step | Slide the potentiometer | Expected |
|---|---|---|
| Warm-up, then calibration (about 20 s) | Keep at 10 (raw_mV near 176) | Green blinks, LCD shows countdown, then READY |
| SAFE test | Press the button, keep slider at 10 | SAFE, blue Engine LED ON for 60 s |
| WARNING test | Press the button, move slider to 65 within the 5 s window | WARNING, Engine LED off, red blinks |
| DANGER test | Press the button, move slider to 145 | ALCOHOL FOUND, continuous buzzer |
| FAULT test | Move slider to the maximum (1023) for over 1 s | SENSOR ERROR E1 |
| Recalibrate | Hold the button for 10 s in READY (service-only; a 3–10 s hold does nothing) | Calibrating again |

Slider positions are the measured Wokwi values: slider 10 gives 176 mV (AI 1.00), slider 65 gives 361 mV (AI 2.19, WARNING), slider 145 gives 630 mV (AI 4.20, DANGER). Watch the Serial Monitor `ai` column and tune `AI_WARNING` / `AI_DANGER` in `config.h`. Recalibration is bounded: the new R0 is accepted only if it is within ±50% of the R0 stored in flash, otherwise the attempt is rejected (3 rejections → FAULT E2). A sensor replacement needs the stored R0 cleared (reflash).

Screenshots for point 4: circuit, code, LCD plus Serial Monitor in SAFE, WARNING, DANGER, and the FAULT case.

## Real hardware
Set `SIMULATION 0` in `config.h`. Wire MQ-3 AO through a 10 k (top) / 15 k (bottom) divider to GPIO34 and power the sensor from 5 V. Let a new sensor burn in (datasheet suggests about 24 h), and use a safe vapour source (hand sanitiser or an ethanol-dabbed swab near the sensor). Nobody should drink for a test. Check whether your relay module is active-low (`RELAY_ACTIVE_HIGH`).

## Serial log
`ms,raw_mV,rs_ohm,ai,state` at 115200 baud. Copy trials into `data/test_log.csv`, then run `python3 analyze_log.py data/test_log.csv` for the PRD success metrics.

## What was and was not verified
- The firmware logic was compiled with g++ against mock Arduino libraries (both `SIMULATION` 1 and 0) and passed scripted tests for boot lock, warm-up, calibration, SAFE, WARNING, DANGER, cool-downs, hysteresis, recalibration and FAULT. See `tests/`. Re-run 2 Dec 2026 after the three firmware fixes (READY gating on AI settling, 10 s service-only recalibration with the ±50% R0 drift band, 2900 mV high-side fault limit): ALL TESTS PASSED (0 failures, 25 checks).
- It was run end to end in the Wokwi editor on 22 Nov 2026 (see the PDF §4); it has **not** been run on real ESP32 hardware.
- Thresholds 2.0 and 4.0 are starting values, not calibrated to real alcohol concentrations.

## Layout
```
sketch.ino  config.h  sensor.h  diagram.json  libraries.txt
analyze_log.py  data/test_log.csv  hardware/PCB_GUIDE.md  tests/
```
The PDF report is in `docs/`, the demo video in `video/`, and the PCB Gerbers in `pcb/`.

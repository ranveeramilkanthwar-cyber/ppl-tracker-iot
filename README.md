# CYBER-HUB // Offline AI Person Tracker, Dual-LED Gesture & IoT Hub

[![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-3b82f6.svg)](https://www.python.org/)
[![YOLOv11](https://img.shields.io/badge/Vision-YOLOv11n%20%2B%20MediaPipe%20ONNX-00f0ff.svg)](https://github.com/ultralytics/ultralytics)
[![Arduino Uno R3](https://img.shields.io/badge/Hardware-Arduino%20Uno%20R3%20%7C%20SG90%20%7C%20TTP223-00979D.svg)](https://www.arduino.cc/)
[![100% Offline](https://img.shields.io/badge/Offline-Zero%20Cloud%20Required-10b981.svg)](#offline--standalone-operation)
[![License: MIT](https://img.shields.io/badge/License-MIT-f59e0b.svg)](#license)

An edge-ready, **100% offline** computer vision and IoT hardware automation platform uniting real-time **YOLOv11n human tracking**, **21-landmark ONNX camera finger gesture counting (`1–5`)**, a **standalone TTP223 capacitive touch controller (`D2`)**, **Odd/Even dual-LED visual signaling (`D5` & `D6`)**, smooth **SG90 servo pan tracking (`D9`)**, and a real-time **Flask Cyber-HUD dashboard**—working reliably with zero cloud dependencies and zero internet access.

---

## Live Cyber-HUD Dashboard

![CYBER-HUB Live Dashboard HUD](docs/images/dashboard_hud.png)

> Real-time telemetry bar (`Inference Speed`, `People in View`, `Servo Pan`, `Active Target`), Dwell-Time Telemetry Matrix, clean HUD video stream, SVG Pan Radar, hardware Odd/Even LED (`D5`/`D6`) & Touch/Gesture tester panel, and live USB serial terminal (`COM4 @ 9600`).

---

## System Architecture

![Offline Edge AI & IoT System Architecture](docs/images/system_architecture.png)

```mermaid
flowchart LR
    subgraph Input["Input Layer (100% Offline)"]
        CAM["USB HD Webcam (DirectShow 640x480)"]
        TCH["TTP223 Touch Sensor (Pin D2)"]
    end

    subgraph Engine["Offline Python + Flask Engine"]
        YOLO["YOLOv11n Person Detector + Pure-Python IOU Tracker"]
        HAND["MediaPipe BlazePalm + HandPose ONNX (1-5 Fingers)"]
        PAN["Hysteresis Deadband Servo Controller"]
        ARB["One-at-a-Time Touch/Camera Arbitrator"]
    end

    subgraph Hardware["Arduino Uno R3 (ATmega328P @ 9600 baud)"]
        UNO["pan_tracker.ino Non-Blocking Loop"]
        L1["Pin D5: LED 1 (Odd & Even)"]
        L2["Pin D6: LED 2 (Even ONLY)"]
        SRV["Pin D9: SG90 Pan Servo (10-170 deg)"]
        OCC["Pin D13 + Pin D8: Occupancy LED & 5V Relay"]
        BUZ["Pin D7: 5V Buzzer"]
    end

    CAM --> YOLO & HAND
    YOLO --> PAN
    HAND --> ARB
    TCH -->|"Interrupts Camera + Works Standalone Without PC"| UNO
    PAN & ARB -->|"Serial TX/RX"| UNO
    UNO --> L1 & L2 & SRV & OCC & BUZ
```

---

## Detailed Documentation Index

| Document | Description |
|---|---|
| **[docs/PROJECT_DOCUMENTATION.md](docs/PROJECT_DOCUMENTATION.md)** | Full software & firmware architecture, API endpoints, serial protocol, and module breakdown |
| **[docs/WIRING_AND_PORT_MAP.md](docs/WIRING_AND_PORT_MAP.md)** | Complete Arduino Uno pinout wiring guide, electrical safety (`LED_MAX = 160`), and diagnostics (`CHECK` / `SELFTEST`) |
| **[docs/WORKINGS_AND_OPERATIONS.md](docs/WORKINGS_AND_OPERATIONS.md)** | Operational deep-dive: deadband tracking math, ROI finger zoom detection, touch debounce, and offline standalone mode |

---

## Hardware Wiring Diagram & Pinout

![Arduino Uno Hardware Wiring Diagram](docs/images/arduino_uno_wiring_diagram.png)

| Component | Arduino Uno Pin | Electrical & Signal Details |
|---|---|---|
| **TTP223 Touch Sensor (`SIG`)** | **D2** (`INPUT`) | `VCC -> 5V`, `GND -> GND`, Active HIGH push-pull output (`15ms` debounce, `400ms` boot-settle) |
| **LED 1 — Primary (`+`)** | **D5** (`PWM ~`) | Lights/blinks on **ALL numbers** (`Odd & Even`); safe `LED_MAX = 160` (~3.2V PWM; `- -> GND`) |
| **LED 2 — Secondary (`+`)** | **D6** (`PWM ~`) | Lights/blinks ONLY on **Even numbers** (`2, 4, 6...`); strictly `0` on Odd; `- -> GND` |
| **5V Buzzer / Alarm** | **D7** (`OUTPUT`) | Active HIGH alert output |
| **5V Relay Module (`IN`)** | **D8** (`OUTPUT`) | **Active LOW** (`LOW = Energized / ON`, `HIGH = OFF`) synchronized with room occupancy |
| **SG90 Micro Servo** | **D9** (`PWM ~`) | Signal wire (`544–2400 µs`), smooth center `90°`, constrained `[10°, 170°]` |
| **Room Occupancy LED** | **D13** (`OUTPUT`) | Auto-ON on confirmed person presence, OFF when room clears |
| **USB HD Webcam** | Laptop USB | Mounted on the SG90 servo pan horn (`DirectShow` auto-locked) |

---

## Odd/Even Dual-LED Rules & Pattern Timing Map

![Odd / Even LED Parity & 6-Second Pattern Timing Map](docs/images/led_pattern_chart.png)

Both **Physical Touch (`D2`)** and **Camera Finger Gestures (`1–5`)** follow strict global rules:
1. **Global Odd Rule (`N % 2 != 0`):** **ONLY LED 1 (`Pin D5`)** activates; **LED 2 (`Pin D6`) stays `0` (OFF)**.
2. **Global Even Rule (`N % 2 == 0`):** **BOTH LED 1 (`Pin D5`) and LED 2 (`Pin D6`)** activate together.
3. **Hard 6.0s Auto-Cutoff (`PATTERN_MAX_MS = 6000`):** Every LED pattern turns OFF automatically by 6.0 seconds max (`ACK:LED_DONE`).
4. **One Input at a Time:** Any touch press on `D2` immediately interrupts an active camera pattern (`TOUCH:INTERRUPT`); holding touch `>= 1.5s` triggers `RESET - ALL LEDS OFF`.

| Number (`N`) | Parity & Active LEDs | Physical Touch Pattern (`D2`, max `6.0s`) | Camera Finger Pattern (`1–5` Fingers, max `6.0s`) |
|---|---|---|---|
| **1** | **ODD** (`D5` only) | Steady Solid ON (`LED_MAX`) | Smooth Fade In & Out (`~3.4s`) |
| **2** | **EVEN** (`D5 + D6`) | Steady Solid ON (`LED_MAX`) | Continuous Fast Blink `200/200ms` (`6.0s`) |
| **3** | **ODD** (`D5` only) | Slow Rhythmic Blink (`600ms ON / 600ms OFF`) | Solid ON `1.0s` then OFF |
| **4** | **EVEN** (`D5 + D6`) | Double Heartbeat Flash (`2x150ms + 800ms pause`) | Formatted Double-Pulse Blinks (`6.0s`) |
| **5** | **ODD** (`D5` only) | Fast Strobe Pulse (`120ms ON / 120ms OFF`) | Palm Solid ON `5.0s` then OFF |
| **6** | **EVEN** (`D5 + D6`) | Smooth Breathing Fade (`0 -> 160 -> 0` over `1.5s`) | — |
| **7** | **ODD** (`D5` only) | Triple Burst (`3x150ms + 900ms` pause) | — |
| **8** | **EVEN** (`D5 + D6`) | Long-Short Morse Wave (`700/200/200/700ms`) | — |
| **>= 9** | Odd `D5` / Even `D5+D6` | Blinks `N` exact times (`200ms ON/OFF`) + pause | — |

---

## Offline & Standalone Operation

- **100% Offline Vision & Dashboard:** All model weights (`yolo11n.pt`, `yolo11n-pose.pt`, `hand_gesture/*.onnx`) and Flask HUD assets run locally with zero external network calls.
- **Pure-Python Tracker:** Uses `SimplePersonTracker` (IOU matching + `model.predict()`) so Windows Application Control environments never fail on native ByteTrack `lap` DLLs.
- **Touch Sensor Without Laptop:** Because `pan_tracker.ino` runs a non-blocking hardware state machine inside `loop()` with a `500 ms` idle UART noise guard, you can disconnect the laptop and power the Arduino Uno from any **5V USB charger, powerbank, or barrel adapter**—all `D2` Touch -> `D5`/`D6` Odd/Even LED patterns continue functioning standalone.

---

## Quickstart & Automated Hardware Launcher

### Option A: One-Click Full Preflight & Launch (`Windows`)
Double-click **`START_ALL.bat`** (or run **`run.bat`**):
1. `[1/6]` Resolves the local Python 3.x binary and stops any stale `app.py` holding `COM4` or the camera.
2. `[2/6]` Verifies all Python dependencies (`opencv-python`, `ultralytics`, `pyserial`, `flask`, `torch`, `pygrabber`, `comtypes`).
3. `[3/6]` Scans DirectShow cameras, avoids virtual/phone cams, and locks the physical **USB HD Camera**.
4. `[4/6]` Auto-detects Arduino Uno (`COM4`), flashes/checks firmware if needed, and runs `CHECK` pin diagnostics (`D2`, `D5`, `D6`, `D9`).
5. `[5/6]` Starts `app.py` cleanly in the background and waits until `http://127.0.0.1:5000/api/status` is live.
6. `[6/6]` Opens `http://127.0.0.1:5000` automatically in your default browser.

### Option B: Manual Terminal Setup
```bash
pip install -r requirements.txt pygrabber comtypes
python hardware_preflight.py camera
python hardware_preflight.py arduino
python app.py
```

---

## Repository Structure

```text
.
├── app.py                                 # Offline Flask HUD, YOLOv11n tracker, gesture arbiter & watchdogs
├── hardware_preflight.py                  # Stop/cleanup, USB DirectShow detector, COM4 flash/check & launcher
├── START_ALL.bat                          # 6-step full verification launcher (recommended entry point)
├── UPLOAD_ARDUINO.bat                     # Standalone Arduino Uno compile/upload helper
├── run.bat / run.cmd / run.ps1            # Quick launch wrappers routing cleanly to START_ALL / app.py
├── OPEN_DASHBOARD.html                    # Instant offline HTML shortcut opening http://127.0.0.1:5000
├── setup_keyword.bat / setup_keyword.ps1  # Optional PATH command installer (`tracker`, `cyberhub`, `ppltracker`)
├── PeopleTracker_Antigravity_app.py       # Lightweight reference tracking prototype
├── uno_touch_pattern_controller.ino       # Standalone Touch-only Odd/Even sketch (Wokwi & bench testing)
├── diagram.json                           # Wokwi circuit schematic for standalone Touch + Dual-LED simulation
├── requirements.txt                       # Python dependencies
├── yolo11n.pt / yolo11n-pose.pt           # Local offline YOLOv11 nano weights
├── arduino/
│   ├── pan_tracker/
│   │   ├── pan_tracker.ino                # Master Arduino Uno firmware (Servo + Relay + D2 Touch + D5/D6 LEDs)
│   │   └── pan_tracker.hex                # Prebuilt ATmega328P hex image for instant flashing
│   └── uno_touch_pattern_controller/
│       └── uno_touch_pattern_controller.ino
├── hand_gesture/
│   ├── finger_counter.py                  # Distance ROI + close-up padded 1-5 extended-finger counter
│   ├── mp_palmdet.py                      # BlazePalm OpenCV ONNX detector
│   ├── mp_handpose.py                     # 21-keypoint hand pose OpenCV ONNX estimator
│   ├── palm_detection_mediapipe_2023feb.onnx
│   └── handpose_estimation_mediapipe_2023feb.onnx
├── docs/
│   ├── PROJECT_DOCUMENTATION.md           # Deep technical architecture, protocols & API reference
│   ├── WIRING_AND_PORT_MAP.md             # Complete pinout, safety rules & Wokwi guide
│   ├── WORKINGS_AND_OPERATIONS.md         # Operational walkthroughs & edge-case behavior
│   └── images/                            # Dashboard UI screenshot, wiring, architecture & waveform charts
└── static/snapshots/                      # Ephemeral snapshot directory (personal captures ignored via .gitignore)
```

---

## License

Released under the [MIT License](https://opensource.org/licenses/MIT).

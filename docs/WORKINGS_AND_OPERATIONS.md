# System Workings & Operational Walkthrough

This document explains how each subsystem operates end-to-end and how edge cases (offline standalone touch, multi-distance gestures, servo jitter, and hot-plug hardware recovery) are handled.

---

## 1. Human Tracking & Hysteresis Servo Control

1. **Pure-Python Person Detection (`SimplePersonTracker`)**:
   - Reads the latest buffered frame from the DirectShow camera thread (`cv2.CAP_DSHOW`, `640x480`), keeping only the freshest frame (`Zero-Lag Buffer Purging`).
   - Runs `yolo11n.pt` (`imgsz=320`, `classes=[0]`) and assigns persistent visitor IDs using pure-Python IOU bounding-box matching (immune to Windows Application Control blocks on C-extension trackers).
2. **Face Anchor & Deadband Tracking States**:
   - Tracks the upper/head centroid of the largest detected person (`Person #id (Face)`), smoothed with an exponential low-pass filter (`0.22 * raw + 0.78 * prev`).
   - **`LOCKED_STILL`**: Inside the center deadband (`|err| <= 60 px`), `step = 0` — zero `PAN:` commands are sent, preventing servo buzz or hunting.
   - **`RECENTERING`**: Once outside `60 px`, glides gently (`0.35°–1.0°` per tick) until within `18 px` of frame center, then locks still again.
   - **`EDGE_TRACK`**: If the person exits left or right, continues turning in the last exit direction for `1.0 s` (unless holding during Hand Gesture Mode).
   - **`SEARCHING`**: Sweeps calmly between `15°` and `165°` (`0.8°` steps) until a visitor enters view.
   - **`ROOM_LOCK` / `MANUAL`**: Immediately clears `is_searching` and holds fixed center (`90°`) or slider angle (`10°–170°`).
3. **Occupancy Lighting Automation**:
   - Two consecutive confirmed frames trigger `LIGHT_ON` (`D13` HIGH, `D8` Relay LOW); departing clears after debounce (`LIGHT_OFF`).

---

## 2. Camera Finger Gesture Detection (`1–5` Fingers)

![Odd / Even LED Parity & 6-Second Pattern Timing Map](images/led_pattern_chart.png)

1. **3-Pass Offline Pipeline (`FingerGestureDetector`)**:
   - **Pass 1 (Full Frame)**: Runs MediaPipe BlazePalm ONNX on `640x480` — handles normal close-range hands in `~10–25 ms`.
   - **Pass 2 (Person / Center Zoom ROI)**: If no palm was detected, crops the detected person's upper body (`rois`) or center 60% of the frame and re-runs BlazePalm, mapping coordinates back cleanly so hands at **0.8 m–2.5 m room distance** still lock accurately.
   - **Pass 3 (Border-Padded Frame)**: For hands close enough to touch the frame edge, adds border padding so BlazePalm locks without wrist clipping.
2. **Landmark Extension Rules (`count_extended_fingers`)**:
   - Computes rotation-invariant Euclidean wrist-to-tip distances (`tip > pip * 1.08`, `tip > mcp * 1.24`) and joint bend angles (`< 65°`) across Index, Middle, Ring, and Pinky, plus tailored thumb abduction geometry to separate `4_FINGERS` from `5 / PALM`.
3. **Debounce & Triggering**:
   - Tolerates single-frame motion-blur drops (`candidate_streak = max(0, candidate_streak - 1)`).
   - Triggers `CAM_NUM:<1..5>` after `>= 2` consecutive matching frames (or `>= 3` frames to switch live between numbers).

---

## 3. Touch Sensor State Machine (`Pin D2`) & Arbitration

1. **Boot-Settle Guard (`BOOT_SETTLE_MS = 400`)**:
   - Prevents power-on capacitive spikes or SG90 startup current dips from triggering false taps; arms touch only once `D2` stays steadily `LOW` for `80 ms`.
2. **Tap Counting & Reset**:
   - **Rising edge**: Immediately sets `activeSource = SRC_TOUCH`, interrupts any active camera pattern (`TOUCH:INTERRUPT`), and flashes `LED 1 (D5)` for `50 ms` for tactile visual feedback.
   - **Falling edge (`20–900 ms`)**: Increments tap count (`TOUCH:TAP=k`).
   - **Pause `1200 ms`**: Locks `activeNumber = k`, emits `TOUCH:LOCK=k,PARITY=ODD|EVEN`, and runs the non-blocking pattern up to **`6000 ms`** before `ACK:LED_DONE`.
   - **Long Hold (`>= 1500 ms`)**: Resets all counts and turns `D5` & `D6` OFF (`RESET - ALL LEDS OFF`).
3. **"One Input at a Time" Synchronization**:
   - While Touch is active, incoming camera triggers receive `BUSY:TOUCH_ACTIVE` from the Uno and yield immediately in Python.
   - Python tracks `touch_lock_until` (`6.0 s` countdown + `1.0 s` failsafe expiry) so dropped USB bytes never strand the system in `TOUCH` lock.
4. **Offline Noise Protection Without Laptop**:
   - When powered standalone without a host laptop, `loop()` clears any partial stray bytes on UART RX (`lastRxCharTime >= 500 ms`), ensuring zero lockups across arbitrary 5V power supplies.

# Project Documentation — Cyber-Hub Offline AI Tracker & IoT Hub

## 1. Architectural Overview

**CYBER-HUB** combines offline edge computer vision with deterministic microcontroller I/O so camera pan tracking, occupancy automation, camera hand-gesture recognition, and capacitive touch input run together without internet access or external cloud APIs.

![Offline System Architecture](images/system_architecture.png)

---

## 2. Software Modules (`Python 3.10+`)

### 2.1 Main Server & Vision Engine (`app.py`)
`app.py` runs four daemon/worker pipelines synchronized with thread locks (`serial_lock`, `frame_lock`, `output_lock`, `data_lock`):

1. **`camera_reader_loop()` (`cv2.CAP_DSHOW`)**:
   - Uses `pygrabber` + `comtypes` to enumerate physical DirectShow cameras while explicitly rejecting virtual/phone camera drivers (`obs`, `virtual`, `droidcam`, `iriun`, `moto`, `phone`, `smart connect`, etc.).
   - Locks physical external USB HD cameras first, with `8.0 s` retry cooldowns and `manual_camera_override` handling so hot-plug recovery never oscillates against explicit UI switches.
2. **`ai_tracking_loop()`**:
   - Runs `YOLOv11n` (`yolo11n.pt`, `classes=[0]`) at `320px` inference size using `SimplePersonTracker` (pure-Python IOU bounding-box ID assignment — zero `lap` / C-extension dependency).
   - Computes target face/head anchor coordinates `(face_cx, face_cy)`, low-pass filters (`alpha = 0.22`), and runs hysteresis deadband pan control (`±60 px` hold, `±18 px` recentering target stop, `1.0 s` out-of-frame `EDGE_TRACK`, continuous `15° <-> 165°` sweep `SEARCHING`).
   - Invokes `FingerGestureDetector.detect(frame, rois=person_rois)` on every frame and arbitrates camera commands (`CAM_NUM:1..5`) against active touch input (`touch_busy`, `input_source == "TOUCH"`).
3. **`serial_reader_loop()` & `serial_auto_reconnect_loop()`**:
   - Reads newline-terminated Arduino telemetry (`TOUCH:INTERRUPT`, `TOUCH:TAP=n`, `TOUCH:LOCK=n,PARITY=...`, `BUSY:TOUCH_ACTIVE`, `ACK:CAM_NUM=...`, `ACK:LED_DONE`, `ACK:LED_OFF`, `RESET - ALL LEDS OFF`).
   - Maintains shared failsafe timers (`touch_lock_until`, `camera_lock_until`) so lost USB packets cannot leave gestures deadlocked.
   - Automatically detects and reconnects `COM4` (or any FTDI/CH340/CP210/Uno port) within 2 seconds if unplugged/replugged.
4. **Flask Web HUD (`http://127.0.0.1:5000`)**:
   - Serves the embedded dark Cyber-HUD template, MJPEG `/video_feed`, polling telemetry `/api/status`, control POST handler `/api/control`, manual snapshots `/api/snapshot_now`, and CSV attendance export `/api/export_attendance`.
   - Reads `arduino/pan_tracker/pan_tracker.ino` on startup as single source of truth (never overwrites `.ino` on disk).

### 2.2 Offline Hand & Finger Counter (`hand_gesture/`)
- **`mp_palmdet.py` (`MPPalmDet`)**: OpenCV DNN wrapper around `palm_detection_mediapipe_2023feb.onnx` (`192x192` SSD anchor-based palm localization).
- **`mp_handpose.py` (`MPHandPose`)**: Crops rotated palm ROIs into `handpose_estimation_mediapipe_2023feb.onnx` and predicts 21 `(x, y, z)` landmarks.
- **`finger_counter.py` (`FingerGestureDetector`)**:
  - **3-Pass Multi-Scale Localization**: Pass 1 (full frame), Pass 2 (zoomed YOLO `person` or center crop mapped back to frame coordinates for `0.8 m–2.5 m` room distance), and Pass 3 (border-padded frame for close-up edge-clipped hands).
  - **Geometry Extension Classifier (`count_extended_fingers`)**: Uses scale-normalized wrist-to-tip/PIP/MCP ratios and vector joint bend angles (`< 65°` straight) plus strict vs relaxed thumb checks so `0..5` counts cleanly regardless of hand orientation or camera mirroring.

### 2.3 Preflight & Automation (`hardware_preflight.py`, `START_ALL.bat`)
- `stop`: Cleanly shuts down prior `app.py` processes via `Win32_Process` inspection so COM ports and DirectShow cameras are released.
- `camera`: Reports DirectShow camera names/indices and tests frame capture resolution.
- `arduino`: Scans active serial ports, checks `PING -> PONG`, auto-flashes prebuilt `pan_tracker.hex` with `avrdude` if needed, and logs live `CHECK` hardware pin diagnostics.
- `launch`: Starts `app.py` detached with `cyberhub.log` / `cyberhub_err.log` and waits up to 55 s for HTTP 200 on `/api/status`.

---

## 3. REST API Reference (`app.py`)

| Endpoint | Method | Purpose |
|---|---|---|
| `/` | `GET` | Renders the live Cyber-HUD web dashboard |
| `/video_feed` | `GET` | Multipart MJPEG stream (`image/jpeg`) with overlaid timestamp and per-person dwell duration |
| `/api/status` | `GET` | Complete live JSON state (`arduino_connected`, `fps`, `people_list`, `current_pan`, `tracker_state`, `input_source`, `active_number`, `active_parity`, `gesture_led_remaining`, `serial_log`) |
| `/api/control` | `POST` | JSON actions: `servo_mode` (`AUTO`/`ROOM_LOCK`/`MANUAL`), `manual_angle`, `invert_servo`, `led_mode` (`AUTO`/`ON`/`OFF`), `force_usb_camera`, `camera_idx`, `reconnect`, `test_touch_num`, `test_cam_num`, `led_pattern_off` |
| `/api/snapshot_now` | `POST` | Saves clean JPEG frame into `static/snapshots/` |
| `/api/export_attendance` | `GET` | Downloads tracked session dwell-time history as CSV |

---

## 4. Arduino Uno Serial Protocol (`9600` Baud, `\n`-Terminated)

### PC -> Arduino Commands
| Command | Action | Acknowledgement |
|---|---|---|
| `PAN:<10..170>` | Moves SG90 servo on `D9` | `ACK:PAN=<angle>` |
| `CENTER` | Centers servo to `90°` | `ACK:CENTER=90` |
| `MODE:AUTO` / `MODE:MANUAL` | Sets servo tracking mode flag | `ACK:MODE=AUTO\|MANUAL` |
| `LIGHT_ON` / `LIGHT_OFF` | Sets `D13` HIGH/LOW and `D8` Relay LOW/HIGH | `ACK:LIGHT=ON\|OFF` |
| `CAM_NUM:<1..5>` | Runs timed Camera LED pattern on `D5` / `D6` (yields if Touch busy) | `ACK:CAM_NUM=<n>,PARITY=ODD\|EVEN` or `BUSY:TOUCH_ACTIVE` |
| `TOUCH_NUM:<n>` | Triggers Touch LED pattern remotely (`<= 6.0 s`) | `TOUCH:LOCK=<n>,PARITY=ODD\|EVEN` |
| `LED_OFF` / `LED6_OFF` | Turns OFF pattern LEDs `D5` & `D6` immediately | `ACK:LED_OFF` |
| `ALARM_ON` / `ALARM_OFF` | Drives `D7` Buzzer + alert LED | `ACK:ALARM=ON\|OFF` |
| `CHECK` | Tests `D2` pull state, `D5`/`D6` LED loads, and `D9` Servo attach | `CONN:D2_TOUCH=...,D5_LED1=...,D6_LED2=...,D9_SERVO=...` |
| `SELFTEST` | Sequentially flashes `D5`, `D6`, `D5+D6`, `D13` | `ACK:SELFTEST=OK` |
| `STATUS` / `PING` / `RESET` | Diagnostics / heartbeat / full hardware reset to `90°` & OFF | `STATUS:...` / `PONG` / `ACK:RESET=OK` |

### Arduino -> PC Events
- `SYSTEM_READY:ARDUINO_UNO_HUB` — Emitted on Uno boot after LED self-check.
- `TOUCH:INTERRUPT` — Physical touch pressed on `D2` while a pattern was running.
- `TOUCH:TAP=<k>` — Validated tap pulse released (`20–900 ms`).
- `TOUCH:LOCK=<n>,PARITY=<ODD|EVEN>` — Locked tap count after `1200 ms` idle pause.
- `RESET - ALL LEDS OFF` — Long touch hold (`>= 1500 ms`).
- `ACK:LED_DONE` — Automatic `<= 6.0 s` pattern cutoff completed cleanly.

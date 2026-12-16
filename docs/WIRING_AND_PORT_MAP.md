# Hardware Wiring & Port Connection Map

![Arduino Uno Hardware Wiring Diagram](images/arduino_uno_wiring_diagram.png)

---

## 1. Master Arduino Uno R3 Pin Connections (`pan_tracker.ino`)

| Arduino Pin | Mode | Connected Device | Wire / Polarity Notes |
|---|---|---|---|
| **D2** | `INPUT` | **TTP223 Capacitive Touch Sensor (`SIG`)** | `VCC -> 5V`, `GND -> GND`, `SIG -> D2` (Active HIGH push-pull output) |
| **D5 (`~`)** | `OUTPUT` (PWM) | **LED 1 — Primary Status LED (`+` Anode)** | Active on **ALL** numbers (Odd & Even); `-` Cathode to `GND` |
| **D6 (`~`)** | `OUTPUT` (PWM) | **LED 2 — Even-Only LED (`+` Anode)** | Active **ONLY** on Even numbers (`2, 4, 6...`); `-` Cathode to `GND` |
| **D7** | `OUTPUT` | **5V Active Buzzer (`+`)** | Negative `-` leg to `GND` |
| **D8** | `OUTPUT` | **5V Relay Module (`IN`)** | **Active LOW** (`LOW = ON`, `HIGH = OFF`); `VCC -> 5V`, `GND -> GND` |
| **D9 (`~`)** | `Servo` PWM | **SG90 Micro Servo (`Signal`)** | Orange = `D9`, Red = `5V`, Brown = `GND` (`544–2400 µs`, clamped `10°–170°`) |
| **D13** | `OUTPUT` | **Room Occupancy LED** | Driven `HIGH` when people are confirmed in view |
| **5V / GND** | Power Rails | Common Sensor, Servo & LED Ground | Tie all component `GND` leads to Uno `GND` |
| **USB Type-B** | Serial (`9600`) | Laptop USB Port (e.g. `COM4`) | Optional: Touch `D2 -> D5/D6` runs standalone without laptop USB |

---

## 2. LED Electrical Safety (`LED_MAX = 160` vs `255`)

- The firmware sets `const int LED_MAX = 160;` (`~63%` PWM duty cycle on `D5` & `D6`, averaging ~3.2V equivalent brightness), protecting **bare 3.3V LEDs** plugged directly into `D5`/`D6` without series resistors during rapid prototyping.
- If you install **220 Ω current-limiting series resistors** on each LED (recommended for continuous bench builds), you can raise `LED_MAX` to `255` in `arduino/pan_tracker/pan_tracker.ino` and `uno_touch_pattern_controller.ino`.

> Note on Uno Timers: `Servo.h` uses hardware **Timer 1** (affecting `analogWrite` on Pins `9` and `10`), while **Pins `5` and `6`** run cleanly on **Timer 0** (~976 Hz PWM). There is **zero timer conflict** between SG90 pan motion and `D5`/`D6` fading/blinking.

---

## 3. Built-In Pin Connection Diagnostics (`CHECK` & `SELFTEST`)

Send `CHECK` over Serial (or run `python hardware_preflight.py arduino`) to test physical wiring automatically:

```text
CONN:D2_TOUCH=OK_DRIVEN_LOW(NOW=0),D5_LED1=OK,D6_LED2=OK,D9_SERVO=ATTACHED_90
```

| Field | Healthy Value | Meaning If Different |
|---|---|---|
| `D2_TOUCH` | `OK_DRIVEN_LOW(NOW=0)` | `FLOATING_UNPLUGGED`: TTP223 `SIG`/`VCC`/`GND` disconnected; `DRIVEN_HIGH...`: sensor held HIGH or active-LOW variant |
| `D5_LED1` | `OK` | `OPEN`: LED 1 missing or reversed polarity between `D5` and `GND` |
| `D6_LED2` | `OK` | `OPEN`: LED 2 missing or reversed polarity between `D6` and `GND` |
| `D9_SERVO` | `ATTACHED_90` | Servo timer attached and centered at `90°` |

---

## 4. Offline Standalone Touch Powering (Laptop Disconnected)

The Touch Sensor controller works even when the laptop USB cable is unplugged:
1. Supply **5V** via a USB phone charger / USB powerbank OR **7–12V DC** via the Uno barrel jack / `VIN`.
2. Wait **~0.5 seconds** after power-on: the Uno flashes `D5` then `D6` briefly and holds `BOOT_SETTLE_MS` (`400 ms` + `80 ms` stable `LOW` check) while TTP223 calibrates its baseline.
3. Tap the sensor (`1..9+` taps) -> LEDs execute the exact Odd (`D5`) / Even (`D5+D6`) patterns for up to **6.0 seconds**.
4. Hold touch **`>= 1.5 s`** anytime to reset all LEDs OFF immediately.

---

## 5. Wokwi Browser Simulation (`diagram.json`)

For pure circuit simulation without physical hardware:
1. Open [Wokwi Arduino Simulator](https://wokwi.com/projects/new/arduino-uno).
2. Load `uno_touch_pattern_controller.ino` as the sketch and `diagram.json` as the hardware layout (`D2` button/touch switch + `D5` green/primary LED + `D6` cyan/secondary LED with 220 Ω resistors).

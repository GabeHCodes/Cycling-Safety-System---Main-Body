# cycling-safety-system — Pi 5

Raspberry Pi 5 software for a smart cycling safety system. Fuses data from ultrasonic distance sensors, an AI camera, and an IMU to deliver real-time directional hazard alerts to the paired [helmet ESP32](https://github.com/GabeHCodes/Cycling-Safety-System---Helmet) via BLE — and streams live sensor data to a local web dashboard and a companion phone app.

---

## System Overview

```
┌─────────────────────────────────────────────────────────┐
│                    Raspberry Pi 5                        │
│                                                          │
│  Sensors                  Core Logic        Outputs      │
│  ──────                   ──────────        ───────      │
│  3× HC-SR04  ──┐                        ┌── BLE → Helmet │
│  IMX500 cam  ──┼──▶  main.py loop  ──▶  ├── Dashboard    │
│  MPU-6050    ──┤   (resolve_commands)   └── TCP → Phone  │
│  3× Buttons  ──┤                        ├── RGB LEDs      │
│  RGB strips  ──┘                        └── TCP → Phone  │
└─────────────────────────────────────────────────────────┘
```

---

## Features

**Ultrasonic distance sensing** — Three HC-SR04 sensors (front, left, right) with spike rejection, median + EMA filtering, per-sensor confidence scoring, and validation gating to prevent false positives.

**AI camera hazard detection** — Sony IMX500 running MobileNetV2 SSD on-chip. Detects cars, trucks, buses, people, bicycles, and motorcycles. Camera-gates the ultrasonic sensors so alerts only fire when a recognised hazard class is visible.

**Crash detection** — MPU-6050 IMU monitors acceleration magnitude and roll angle. A crash is confirmed when both a >2.5g impact and a >60° tilt occur simultaneously, triggering an immediate `CRASH` command to the helmet and a phone alarm.

**Turn signals** — Three arcade buttons (GPIO 17, 22, 27) handle right signal, left signal, and emergency dismiss. Toggle on first press, off on second.

**RGB LED turn indicators** — Two addressable RGB LED strips (pins TBD) mounted on the bike frame act as visual turn signals, mirroring the button state. Left strip lights on a left signal, right strip on a right signal.

**BLE helmet alerts** — Directional `LEFT_LOW`, `LEFT_HIGH`, `RIGHT_LOW`, `RIGHT_HIGH`, and `CRASH` commands sent to the helmet ESP32 over BLE. Commands are diffed and only transmitted on change.

**Live web dashboard** — FastAPI + Uvicorn server on port 8000 serving a real-time sensor readout, alert log, and live camera feed (MJPEG).

**TCP phone server** — Broadcasts crash events to an iOS/Android companion app on port 9000.

---

## Alert Levels

| Level    | Trigger distance | Helmet command |
|----------|-----------------|----------------|
| `LOW`    | ≤ 100 cm        | `{side}_LOW`   |
| `HIGH`   | ≤ 50 cm         | `{side}_HIGH`  |
| `CRASH`  | IMU crash event  | `CRASH`        |

---

## Hardware

| Component | Interface | Notes |
|-----------|-----------|-------|
| Raspberry Pi 5 | — | Host device |
| 3× HC-SR04 | GPIO (lgpio) | Front: pins 5/6 · Left: 16/26 · Right: 23/24 |
| Sony IMX500 | CSI (Picamera2) | MobileNetV2 SSD model |
| MPU-6050 | I2C (bus 1, 0x68) | Accel + gyro |
| 3× arcade buttons | GPIO (RPi.GPIO) | Left: 22 · Right: 17 · Emergency: 27 |
| 2× RGB LED strips | GPIO (TBD) | Left + right turn indicators |
| Arduino Nano ESP32 | BLE (Bleak) | Helmet controller |

---

## Project Structure

```
bike/
├── main.py            # Main async loop — sensor fusion, BLE, shared state
├── run.py             # Launcher — starts all subsystems together
├── dashboard.py       # FastAPI dashboard server (port 8000)
├── shared_state.py    # Thread-safe state bus between processes
├── calibrate_pi.py    # IMU calibration utility
├── sensors/
│   ├── ultrasonic.py  # HC-SR04 manager with filtering + camera gating
│   ├── camera.py      # IMX500 hazard detection (MobileNetV2 SSD)
│   ├── imu.py         # MPU-6050 accel/gyro + crash detection
│   ├── led.py         # Arcade button controller (turn signals + emergency)
│   └── rgb_led.py     # RGB LED strip controller (turn signal indicators)
├── server/
│   └── server.py      # TCP crash-event server for phone app (port 9000)
└── templates/
    └── index.html     # Dashboard UI
```

---

## Getting Started

### Dependencies

```bash
pip install bleak fastapi uvicorn lgpio smbus2 RPi.GPIO picamera2 rpi-ws281x
```

> The IMX500 model file is expected at:
> `/usr/share/imx500-models/imx500_network_ssd_mobilenetv2_fpnlite_320x320_pp.rpk`

### Run

```bash
python3 run.py
```

This starts three subsystems in parallel:
- **TCP phone server** on port 9000
- **Web dashboard** on port 8000 — open `http://<pi-ip>:8000` in a browser
- **Main sensor + BLE loop**

### Feature flags

Individual subsystems can be toggled at the top of `main.py` for isolated testing:

```python
ENABLE_BLUETOOTH  = True
ENABLE_ULTRASONIC = True
ENABLE_CAMERA     = True
ENABLE_LEDS       = True
ENABLE_RGB_LEDS   = True
ENABLE_IMU        = True
```

Set `DEBUG = True` for verbose per-loop console output.

---

## Companion Repository

Helmet firmware (Arduino Nano ESP32):
[Cycling-Safety-System---Helmet](https://github.com/GabeHCodes/Cycling-Safety-System---Helmet)

BLE UUIDs must match between both repos:
- Service: `12345678-1234-5678-1234-56789abcdef0`
- Characteristic: `12345678-1234-5678-1234-56789abcdef1`

---

## License

MIT

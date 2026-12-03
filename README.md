# 🛡️ Guardian — ESP32-CAM Smart Home Security System

**Guardian** is a Wi-Fi-enabled smart home security and visitor verification prototype powered by an **AI-Thinker ESP32-CAM** and an **HC-SR501 PIR motion sensor**. When movement is detected, it immediately captures a fresh live photo, sends an instant alert to **Telegram** with inline **`ALLOW`** and **`DENY`** buttons, and triggers local physical responses via status LEDs and a 5V active buzzer.

## ✨ Features
- **Instant Motion Capture:** Triggers on PIR rising-edge detection (`GPIO 13`), flushes stale camera buffers, and captures a live JPEG frame.
- **Two-Way Telegram Access Control:**
  - **`ALLOW` (`/allow`):** Lights the Green status LED (`GPIO 12`) to grant entry.
  - **`DENY` (`/deny`):** Lights the Red alert LED (`GPIO 2`) and pulses the 5V active buzzer (`GPIO 15`).
- **Remote Chat Commands:** Supports `/arm`, `/disarm`, `/status`, and `/photo` directly from Telegram.
- **Live MJPEG Video Stream:** Hosts a local live camera stream (`http://<ESP32-IP>:81/stream`) over Wi-Fi.

## 🧰 Hardware Required & Pinout
| Component | Pin / Leg | ESP32-CAM Pin | Notes |
| :--- | :--- | :--- | :--- |
| **HC-SR501 PIR Sensor** | VCC / GND / OUT | `5V` / `GND` / `GPIO 13` | Detects human movement |
| **5V Active Buzzer** | `+` / `-` | `GPIO 15` / `GND` | Audible siren on `DENY` |
| **Red Alert LED** | Anode (`+`) / Cathode (`-`) | `GPIO 2` (via `220Ω` resistor) / `GND` | Intrusion / `DENY` indicator |
| **Green Status LED** | Anode (`+`) / Cathode (`-`) | `GPIO 12` (via `220Ω` resistor) / `GND` | Access `ALLOW` indicator |

## 📂 Repository Structure
```text
├── Guardian_ESP32_CAM/
│   ├── Guardian_ESP32_CAM.ino   # Main firmware (PIR, Telegram bot, LEDs & buzzer logic)
│   ├── camera_web_server.cpp    # Live MJPEG HTTP stream server
│   ├── camera_index.h           # Compressed web stream UI assets
│   └── camera_pins.h            # AI-Thinker ESP32-CAM pin definitions
└── README.md

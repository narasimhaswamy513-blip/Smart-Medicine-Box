# 💊 Smart Medicine Box — ESP32 & IoT

An ESP32-based medicine reminder prototype designed to alert users at scheduled times and record compartment updates through Firebase.

## ✨ Features

- Four medicine compartments with individual LED reminders
- DS3231 real-time clock for scheduled alerts
- Buzzer notification when medicine is due
- Push-button acknowledgement to mark an active reminder as handled
- Firebase status, alert and remaining-count updates
- Serial Monitor time display for basic debugging

## 🧰 Hardware

| Component | Purpose |
|---|---|
| ESP32 | Main controller and Wi-Fi connectivity |
| DS3231 RTC | Maintains time for scheduled reminders |
| LEDs × 4 | Compartment reminder indicators |
| Buzzer | Audible reminder |
| Push button | Acknowledge active reminders |

## 🔌 Pin Configuration

| Function | ESP32 GPIO |
|---|---:|
| Buzzer | 15 |
| Acknowledge button | 4 |
| Compartment LED 1 | 13 |
| Compartment LED 2 | 5 |
| Compartment LED 3 | 18 |
| Compartment LED 4 | 19 |

Check your wiring and board pinout before powering the circuit.

## ⚙️ How It Works

1. The ESP32 reads the current date and time from the DS3231.
2. It checks the configured reminder time for each compartment.
3. When a reminder is due, the corresponding LED and buzzer are activated.
4. Pressing the acknowledgement button clears active LED reminders and decrements the relevant local compartment count.
5. The updated count and alert state are sent to Firebase.

## 💻 Software & Libraries

- Arduino IDE
- ESP32 board support package
- RTClib
- WiFi library for ESP32
- IOXhop Firebase ESP32 library

## 🚀 Getting Started

1. Install ESP32 board support in Arduino IDE.
2. Install the libraries listed above.
3. Open `smart_medicine_box.ino`.
4. Add your Wi-Fi and Firebase configuration locally.
5. Set the medicine schedule and initial compartment counts to match your setup.
6. Select your ESP32 board and port, upload the sketch, and open Serial Monitor at **115200 baud**.

> **Credential safety:** Never commit real Wi-Fi passwords, Firebase secrets or private keys to a public repository. Use placeholders in shared code and configure secrets locally.

## 🗂️ Repository Contents

- `smart_medicine_box.ino` — ESP32 firmware
- `README.md` — project documentation
- `LICENSE` — license

## 🔭 Possible Improvements

- Mobile application with reminder configuration
- Per-compartment acknowledgement and improved missed-dose handling
- Better retry and connection-status handling for Firebase
- Enclosure design and wiring photographs
- Event history and missed-reminder reporting

## 👨‍💻 Author

**Narasimha Swamy S** · Electronics & Communication Engineering

---

⭐ If this project is useful, consider starring the repository.

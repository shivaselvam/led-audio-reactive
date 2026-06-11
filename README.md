# 💡 LED Audio Reactive System
### ESP8266 + WS2812B + Arduino Uno | Real-Time Audio Visualization

![Status](https://img.shields.io/badge/Status-Completed-00C853?style=for-the-badge)
![Hardware](https://img.shields.io/badge/Hardware-ESP8266%20%7C%20Arduino%20Uno-00979D?style=for-the-badge&logo=arduino&logoColor=white)
![LEDs](https://img.shields.io/badge/LEDs-WS2812B%20RGB-FF6D00?style=for-the-badge)

---

## 📌 Overview

A real-time **audio-reactive LED lighting system** using ESP8266 (WLED firmware) and Arduino Uno with WS2812B RGB LED strips. The system responds to ambient sound via a microphone module and creates dynamic light patterns synchronized to music or sound.

---

## ✨ Features

- 🎵 **Real-time audio response** — LEDs react instantly to sound/music
- 🌈 **Dynamic color patterns** — frequency-based color mapping
- 📡 **WLED firmware** — WiFi control via mobile app
- 🎛️ **Dual strip control** — two independent WS2812B strips
- 📱 **Mobile app control** — WLED app for iOS/Android
- ⚡ **Low latency** — near-instant response to audio input

---

## 🛠️ Hardware Components

| Component | Specification | Quantity |
|---|---|---|
| ESP8266 | NodeMCU v3 | 1 |
| Arduino Uno | ATmega328P | 1 |
| WS2812B LED Strip | 60 LEDs/m, 5V | 2 strips |
| Microphone Module | MAX4466 / KY-037 | 1 |
| Power Supply | 5V 10A | 1 |
| Resistor | 330Ω | 2 |
| Capacitor | 1000µF 6.3V | 1 |

---

## 🔌 Circuit Diagram

```
Microphone Module
      ↓ (Analog Signal)
Arduino Uno (A0)
      ↓ (Serial / PWM)
ESP8266 (GPIO)
      ↓
WS2812B Strip 1 (Data Pin D1)
WS2812B Strip 2 (Data Pin D2)
```

---

## 💻 Software

| Software | Purpose |
|---|---|
| WLED Firmware | ESP8266 LED control |
| Arduino IDE | Arduino programming |
| WLED Mobile App | WiFi control interface |

---

## 🚀 Setup Instructions

1. Flash **WLED firmware** to ESP8266 via Arduino IDE
2. Upload **audio processing sketch** to Arduino Uno
3. Connect microphone to Arduino A0 pin
4. Wire WS2812B strips to ESP8266 GPIO pins
5. Power on and connect to WLED WiFi hotspot
6. Open WLED app → enable audio reactive mode

---

## 👨‍💻 Developer

**Sivaselvam P** — IoT & Embedded Systems Engineer  
📧 psivaselvam2@gmail.com  
🔗 [LinkedIn](https://www.linkedin.com/in/sivaselvam-p-976097192/)

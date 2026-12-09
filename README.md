
# ❤️ ESP32-Based Health Monitoring System

<p align="center">
  <b>Real-Time Heart Rate, SpO2 & Temperature Monitoring Using ESP32</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Platform-ESP32-blue">
  <img src="https://img.shields.io/badge/Language-Embedded%20C++-orange">
  <img src="https://img.shields.io/badge/Technology-IoT-green">
  <img src="https://img.shields.io/badge/Status-Developing-yellow">
</p>

## 📌 About the Project

The ESP32-Based Health Monitoring System is an IoT project designed to monitor important health parameters in real time. It uses the MAX30102 sensor to measure heart rate and blood oxygen saturation (SpO2), while the DHT11 sensor measures ambient temperature and humidity. The ESP32 processes the readings and displays them on a Wi-Fi-enabled web dashboard.

## ✨ Features

- ❤️ Real-Time Heart Rate Monitoring (BPM)
- 🩸 Blood Oxygen Saturation (SpO2)
- 🌡️ Temperature Monitoring (°C)
- 💧 Humidity Monitoring (%)
- 📡 ESP32 Wi-Fi Connectivity
- 📊 Live Web Dashboard
- 🔄 Real-Time Sensor Updates

## 🛠️ Hardware Components

| Component | Purpose |
|---|---|
| ESP32 DevKit V1 | Main Controller |
| MAX30102 | Heart Rate & SpO2 |
| DHT11 | Temperature & Humidity |

## 🔌 Pin Configuration

### MAX30102 Sensor

| Sensor Pin | ESP32 Pin |
|---|---|
| VIN | 3.3V |
| GND | GND |
| SDA | GPIO 21 |
| SCL | GPIO 22 |

### DHT11 Sensor

| Sensor Pin | ESP32 Pin |
|---|---|
| VCC | 3.3V |
| GND | GND |
| DATA | GPIO 4 |

## ⚙️ Working Principle

1. The MAX30102 detects pulse signals and estimates heart rate and SpO2.
2. The DHT11 measures ambient temperature and humidity.
3. The ESP32 collects and processes sensor data.
4. The ESP32 connects to a Wi-Fi network.
5. Sensor readings are displayed on a live web dashboard.

## 💻 Technologies Used

- ESP32
- Embedded C++
- Arduino IDE
- HTML
- CSS
- JavaScript
- IoT

## 🚀 Future Improvements

- Mobile Application Integration
- Cloud Data Storage
- Historical Data Monitoring
- Remote Health Monitoring
- Additional Health Sensors

## ⚠️ Disclaimer

This project is developed for educational and demonstration purposes only. It is not intended for medical diagnosis or clinical use. DHT11 measures ambient temperature, not body temperature.

## 👨‍💻 Author

**S. Harshit Settipalli**

Mechatronics Engineering | Embedded Systems | IoT

---

<p align="center">
  ⭐ If you find this project interesting, consider giving it a star!
</p>


# ESP32-Based Health Monitoring System

## Description
An IoT-based health monitoring system using ESP32, MAX30102, and DHT11 sensors to monitor heart rate, blood oxygen saturation (SpO2), and ambient temperature in real time. The system displays sensor readings through a Wi-Fi-enabled web dashboard.

## Features
- Real-time Heart Rate Monitoring (BPM)
- Blood Oxygen Level Monitoring (SpO2)
- Temperature Monitoring (°C)
- Wi-Fi Connectivity
- Live Web Dashboard
- Real-Time Sensor Data Updates

## Components Used
| Component | Function |
|---|---|
| ESP32 DevKit V1 | Main controller |
| MAX30102 | Heart rate and SpO2 measurement |
| DHT11 | Temperature and humidity measurement |

## Pin Connections

### MAX30102
| MAX30102 | ESP32 |
|---|---|
| VIN | 3.3V |
| GND | GND |
| SDA | GPIO 21 |
| SCL | GPIO 22 |

### DHT11
| DHT11 | ESP32 |
|---|---|
| VCC | 3.3V |
| GND | GND |
| DATA | GPIO 4 |

## Working Principle
1. The MAX30102 sensor detects pulse signals and estimates heart rate and SpO2.
2. The DHT11 sensor measures ambient temperature and humidity.
3. The ESP32 processes the sensor readings.
4. The ESP32 connects to Wi-Fi.
5. Live readings are displayed on a web dashboard.

## Technologies Used
- Arduino IDE
- Embedded C++
- ESP32
- IoT
- HTML
- CSS
- JavaScript

## Applications
- Educational healthcare projects
- Basic health parameter monitoring demonstrations
- IoT-based monitoring systems
- Embedded systems development

## Future Improvements
- Mobile application integration
- Cloud data storage
- Historical data visualization
- Additional health sensors
- Remote health monitoring

## Disclaimer
This project is developed for educational and demonstration purposes. Sensor readings are not intended for medical diagnosis or clinical decisions.

## Author
S. Harshit 

## License
MIT License

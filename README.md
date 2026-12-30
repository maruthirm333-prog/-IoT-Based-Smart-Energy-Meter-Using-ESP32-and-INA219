# -IoT-Based-Smart-Energy-Meter-Using-ESP32-and-INA219
PROTOX
# ⚡ IoT-Based Smart Energy Meter Using ESP32 and INA219

## 📌 Project Overview

This project is an IoT-based Smart Energy Meter developed using ESP32 and the INA219 voltage and current sensor.

The system measures the voltage, current, power and energy consumption of a connected DC load. The readings are displayed on an OLED display and can also be monitored through a real-time web dashboard using Wi-Fi.

The main objective is to develop a low-cost and simple energy monitoring system that provides real-time electrical measurements.

## 🎯 Objectives

Measure voltage and current of a DC load.
Calculate power consumption.
Monitor energy consumption over time.
Display live readings on an OLED display.
Provide a web dashboard for remote monitoring over a local Wi-Fi connection.
Develop an affordable IoT-based energy monitoring prototype.

## 🛠️ Components Used

| Sl. No. | Component | Quantity |
|---|---|---|
| 1 | ESP32 Development Board | 1 |
| 2 | INA219 Sensor Module | 1 |
| 3 | OLED Display (I2C) | 1 |
| 4 | 12V DC Adapter | 1 |
| 5 | 12V DC LED Module | 1 |
| 6 | Fuse and Fuse Holder | 1 |
| 7 | Jumper Wires | 1 Set |
| 8 | Breadboard | As required |

## ⚙️ Technologies Used

Arduino IDE
Embedded C/C++
ESP32 Wi-Fi
I2C Communication
HTML
CSS
JavaScript

## 🔍 Working Principle

The 12V DC adapter supplies power to the connected LED load.
The INA219 sensor measures the voltage and current consumed by the load.
The ESP32 receives measurement data from the INA219 through I2C communication.
The ESP32 calculates power and energy consumption.
The OLED display shows the electrical measurements.
The ESP32 hosts a local web server that provides a dashboard for live monitoring through Wi-Fi.

## 📊 Parameters Measured

Voltage (V)
Current (mA)
Power (W)
Energy Consumption (Wh)

## 🌐 Web Dashboard

The project includes a web dashboard hosted directly on the ESP32.

Dashboard features:
- Real-time voltage monitoring.
- Current consumption monitoring.
- Power measurement.
- Energy consumption tracking.
- Live power history graph.
- Wi-Fi-based local monitoring.

## 📐 Communication

The INA219 sensor and OLED display communicate with the ESP32 using the I2C protocol.

| ESP32 Pin | Connected Component |
|---|---|
| GPIO 21 (SDA) | INA219 SDA and OLED SDA |
| GPIO 22 (SCL) | INA219 SCL and OLED SCL |
| 3.3V | INA219 VCC and compatible OLED supply |
| GND | Common Ground |

## 🚀 How to Run the Project

Install Arduino IDE.
Install the required ESP32 board package.
Install the Adafruit INA219 library.
Install the Adafruit SSD1306 library.
Install the Adafruit GFX library.
Connect the hardware according to the circuit diagram.
Upload the Arduino program to ESP32.
Connect your laptop or mobile to the ESP32 Wi-Fi hotspot.
Open the dashboard using the ESP32 IP address.

## 📈 Applications

DC energy monitoring.
Laboratory experiments.
Electronics projects.
Educational IoT applications.
Low-voltage power monitoring.

## 🔮 Future Improvements

Historical energy data storage.
Daily and monthly energy reports.
Cloud-based monitoring.
Mobile application integration.
Multiple load monitoring.
Energy consumption alerts.

## 👨‍💻 Project Development

Developed as an electronics and IoT-based engineering project using ESP32, INA219 and OLED display technology.

Project Name: PROTOX Smart Energy Meter

Category: Internet of Things (IoT) / Embedded Systems

Status: Working Prototype

---

⭐ If you find this project useful, consider giving this repository a star!

above are 2 projects so create a repo of 2 and uplaod it

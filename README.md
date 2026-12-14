
# EnviroMonitor

## Overview

EnviroMonitor is an ESP32-based environmental monitoring system developed using C++ to collect, process, and display real-time environmental data.

The system monitors CO₂ concentration, temperature, humidity, ambient light, and proximity. Sensor readings are displayed on a 2.8-inch TFT screen, with additional output through the Serial Monitor for debugging.

## Features

* Real-time CO₂, temperature, and humidity monitoring
* Ambient light measurement
* Dual ultrasonic proximity detection
* TFT graphical dashboard
* Three-button menu navigation
* LED indicators and buzzer alerts
* Sensor initialization and connectivity checks

## Hardware

* ESP32 Development Board
* SCD30 Environmental Sensor
* LDR Photoresistor
* Two Ultrasonic Sensors
* 2.8-inch SPI TFT Display (ILI9341)
* Three Pushbuttons
* LEDs and Buzzer
* Resistors, Breadboard, and Jumper Wires

## Communication Protocols

| Component | Communication |
| :--- | :--- |
| SCD30 | I²C |
| TFT Display | SPI |
| LDR | Analog Input (ADC) |
| Ultrasonic Sensors | Digital GPIO |
| Pushbuttons | Digital GPIO |
| LEDs and Buzzer | GPIO |

## Pin Assignments

| Component | ESP32 Pin |
| :--- | :--- |
| SCD30 SDA | GPIO 21 |
| SCD30 SCL | GPIO 22 |
| TFT CS | GPIO 5 |
| TFT DC | GPIO 2 |
| TFT RST | GPIO 4 |
| TFT MOSI | GPIO 23 |
| TFT SCK | GPIO 18 |
| LDR | GPIO 34 |
| Up Button | GPIO 32 |
| Down Button | GPIO 33 |
| Select Button | GPIO 25 |

## Operation

EnviroMonitor provides three menu sections:

* **Environment:** Displays CO₂, temperature, humidity, and ambient light readings.
* **Connectivity:** Displays Wi-Fi and sensor connectivity information.
* **System Status:** Displays the operational status of system components.

Three physical pushbuttons provide menu navigation and selection. Sensor readings are also printed to the Serial Monitor for debugging.

## Technologies Used

* C++
* Arduino IDE
* ESP32
* I²C and SPI
* GPIO and ADC
* Embedded Systems Programming
* Sensor Integration

## Software Requirements

* Arduino IDE and ESP32 Board Support Package
* Adafruit GFX Library
* Adafruit ILI9341 Library
* SparkFun SCD30 Arduino Library

## Future Development

* **ESP32-CAM:** Capture images when specific environmental or proximity events occur.
* **Online Database:** Transmit sensor readings over Wi-Fi for remote storage and access.
* **Remote Dashboard:** Display live readings and historical environmental data through a web interface.

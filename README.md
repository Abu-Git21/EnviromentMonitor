
# EnviroMonitor

## Overview

EnviroMonitor is an ESP32 based environmental monitoring system designed to collect, process, and display real time environmental data.

The system monitors carbon dioxide (CO₂) concentration, temperature, humidity, ambient light, and proximity. Sensor readings are displayed on a 2.8 inch TFT display and sent to the Serial Monitor for testing and debugging.

The project combines embedded C++ programming, sensor integration, analog to digital conversion, I²C communication, SPI communication, and GPIO control to create an interactive environmental monitoring system.

## Features

* Real time CO₂ monitoring
* Temperature and humidity monitoring
* Ambient light measurement
* Dual ultrasonic proximity detection
* Live TFT display dashboard
* Three pushbutton menu controls
* LED indicators and buzzer alerts
* Serial Monitor output for debugging
* Sensor initialization and connectivity checks
* Real time environmental data visualization

## Hardware

* ESP32 Development Board
* SCD30 CO₂, Temperature, and Humidity Sensor
* LDR Photoresistor
* Two Ultrasonic Sensors
* 2.8 inch SPI TFT Display (ILI9341)
* Three Pushbuttons
* LED Indicators
* Buzzer
* 10 kΩ Resistor
* Breadboard and Jumper Wires

## System Components

### ESP32 Microcontroller

The ESP32 serves as the main controller of EnviroMonitor. It processes sensor readings, manages peripheral communication, updates the display, and handles user inputs.

Its built in Wi-Fi and Bluetooth capabilities also provide opportunities for future wireless monitoring and remote data access.

### SCD30 Environmental Sensor

The SCD30 measures three environmental parameters:

* Carbon dioxide concentration
* Temperature
* Relative humidity

The sensor communicates with the ESP32 using the I²C protocol.

### LDR Light Sensor

The light dependent resistor (LDR) measures ambient light levels. It connects to an analog input on the ESP32, allowing the system to measure changes in light intensity using the built in ADC.

### Ultrasonic Sensors

Two ultrasonic sensors provide proximity detection and distance measurements. The ESP32 processes their signals to detect nearby objects and support proximity alerts.

### TFT Display

The 2.8 inch ILI9341 TFT display provides a real time dashboard showing:

* CO₂ concentration
* Temperature
* Humidity
* Ambient light levels
* System and sensor information

The display communicates with the ESP32 using the SPI protocol.

### Pushbuttons

Three physical pushbuttons provide user interaction and menu navigation.

* Up Button
* Down Button
* Select Button

The buttons allow users to navigate between the different system sections and select menu options.

### LED Indicators and Buzzer

LED indicators provide visual feedback about system conditions, while a buzzer provides audible alerts when abnormal environmental conditions or proximity events are detected.

## Communication Protocols

| Component | Communication Method |
| :--- | :--- |
| SCD30 | I²C |
| LDR | Analog Input (ADC) |
| TFT Display | SPI |
| Ultrasonic Sensors | Digital GPIO |
| Pushbuttons | Digital GPIO |
| LED Indicators | Digital GPIO |
| Buzzer | GPIO Control |

## Project Structure

```text
EnviroMonitor/
├── EnviroMonitor.ino
├── EnviroMonitor.h
├── README.md
├── LICENSE
└── .gitignore
```

## Technologies Used

* C++
* Arduino IDE
* ESP32
* I²C
* SPI
* GPIO
* Analog to Digital Conversion (ADC)
* Embedded Systems Programming
* Sensor Integration
* Hardware Debugging

## Hardware Requirements

* ESP32 development board
* SCD30 CO₂, temperature, and humidity sensor
* 2.8 inch SPI TFT display (ILI9341)
* Light dependent resistor (LDR)
* Two ultrasonic sensors
* Three pushbuttons
* LEDs and buzzer
* 10 kΩ resistor
* Breadboard and jumper wires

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

## Software Requirements

* Arduino IDE
* ESP32 board support package
* Adafruit GFX Library
* Adafruit ILI9341 Library
* SparkFun SCD30 Arduino Library

## Installation

1. Install the Arduino IDE and ESP32 board support package.
2. Install the required libraries through the Arduino Library Manager.
3. Download or clone this repository.
4. Open `EnviroMonitor.ino` in the Arduino IDE.
5. Connect the ESP32 and select the appropriate board and port.
6. Upload the code to the ESP32.

## Operation

EnviroMonitor provides three menu sections:

* **Environment:** Displays temperature, humidity, CO₂ concentration, and ambient light readings.
* **Connectivity:** Displays Wi-Fi and sensor connectivity information.
* **System Status:** Displays the operational status of the system components.

The three pushbuttons provide menu navigation and selection. Sensor readings are also printed to the Serial Monitor for debugging and testing.

## Technical Implementation

The system uses I²C communication to retrieve environmental measurements from the SCD30 and SPI communication to control the TFT display.

The LDR connects to an analog input and uses the ESP32 ADC to measure relative ambient light levels. Digital GPIO pins handle pushbutton inputs, LED indicators, buzzer control, and ultrasonic sensor communication.

The ESP32 processes the incoming sensor data and updates the display to provide real time environmental information. Hardware and software components are integrated into a single embedded monitoring system.

## Future Development

Planned improvements include:

* **ESP32-CAM Integration:** Adding a camera subsystem to capture images when specific environmental or proximity events are detected.
* **Online Database Integration:** Transmitting sensor readings over Wi-Fi to an online database for remote storage and access.
* **Historical Data Analysis:** Storing environmental measurements over time to identify patterns and changes in environmental conditions.
* **Remote Monitoring:** Developing a web based dashboard to view live sensor readings and historical data remotely.

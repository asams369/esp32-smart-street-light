# esp32-smart-street-light
IoT-based smart street lighting and environmental monitoring system using ESP32, sensors and a Wi-Fi web dashboard.
IoT-Based Smart Street Lighting and Environmental Monitoring System Using ESP32

1. Project Overview

This project presents an IoT-based smart street lighting prototype developed using an ESP32 microcontroller. It integrates multiple sensors to monitor environmental conditions and control street light LEDs automatically.

The system also provides a Wi-Fi-based web dashboard that allows users to monitor sensor readings and control the lights through a smartphone.

2. Objectives

- Develop an automated street lighting prototype.
- Detect ambient light conditions using LDR sensors.
- Detect vehicles or objects using IR sensors.
- Monitor rain conditions.
- Measure temperature and humidity.
- Provide wireless monitoring and manual control through a web dashboard.

3. Hardware Components

- ESP32 development board
- 2 LDR sensors
- 2 IR obstacle detection sensors
- Rain sensor module
- DHT11 temperature and humidity sensor
- 2 LEDs
- 2 × 220 Ω resistors
- Breadboard and jumper wires

4. Pin Configuration

Component| ESP32 GPIO
LDR 1| GPIO 34
LDR 2| GPIO 35
IR Sensor 1| GPIO 25
IR Sensor 2| GPIO 26
Rain Sensor| GPIO 27
DHT11| GPIO 4
LED 1| GPIO 12
LED 2| GPIO 13

5. Working Principle

The ESP32 reads the values from the LDR, IR and rain sensors and uses programmed control logic to operate the two LEDs.

The DHT11 sensor measures temperature and humidity for environmental monitoring.

A Wi-Fi access point is created by the ESP32, allowing a smartphone to connect to the system and access its local web dashboard.

The dashboard provides:

- Live sensor readings.
- Day/night status.
- IR sensor detection status.
- Rain status.
- Temperature and humidity readings.
- AUTO and MANUAL operating modes.
- Manual LED control.

6. Technologies Used

ESP32, Arduino IDE, Embedded C/C++, IoT, Wi-Fi, HTML, CSS, JavaScript and sensor interfacing.

7. Future Improvements

- PWM-based LED brightness control.
- MQTT/cloud-based remote monitoring.
- Energy consumption measurement.
- Fault detection and alerts.
- Scaling the prototype to multiple street lights.

8. Project Status

Physical prototype developed and tested with sensor-based LED control and a local Wi-Fi web dashboard.

9. Author

B.Tech Electrical and Electronics Engineering Student

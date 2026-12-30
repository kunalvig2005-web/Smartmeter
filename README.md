# Smart Energy Meter with Theft Detection ⚡

## Project Overview
The Smart Energy Meter with Theft Detection is an IoT-based electronics project designed to monitor electrical energy consumption and identify abnormal electricity usage. The system uses an ESP8266 (NodeMCU) microcontroller and an ACS712 current sensor to measure current consumption. It displays real-time readings on an LCD and uses a buzzer and relay to provide alerts and control the electrical supply when suspicious activity is detected.

## Hardware Components Used
- **ESP8266 NodeMCU:** Main microcontroller for processing sensor data and controlling the system.
- **ACS712 Current Sensor:** Measures electrical current flowing through the circuit.
- **16×2 LCD with I2C Module:** Displays current readings and system status.
- **Relay Module:** Controls the electrical supply.
- **Buzzer:** Provides an audible alert when abnormal activity is detected.
- **Push Buttons / Switches:** Used for system control and input operations.
- **Jumper Wires:** For circuit connections.
- **Power Supply:** Provides power to the circuit.
- **Breadboard:** Used for circuit prototyping.

## Software and Tools Used
- **Arduino IDE:** Writing, compiling and uploading the program.
- **Embedded C/C++:** Programming the NodeMCU microcontroller.
- **ESP8266 Board Package:** Configuring and programming the NodeMCU.
- **LiquidCrystal_I2C Library:** Controlling the I2C LCD display.
- **Serial Monitor:** Monitoring sensor readings and debugging.
- **USB Cable:** Uploading code to the microcontroller.

## Working Principle
1. The ACS712 current sensor continuously measures the current flowing through the electrical circuit.
2. The ESP8266 processes the sensor readings.
3. Electrical consumption readings are displayed on the LCD.
4. The system monitors abnormal current conditions to identify possible electricity theft or unauthorized usage.
5. When suspicious activity is detected, the buzzer generates an alert.
6. The relay can control or disconnect the electrical supply based on the programmed conditions.

## Key Features
- Real-time current monitoring.
- Abnormal electricity usage detection.
- LCD-based monitoring and display.
- Audible theft alerts using a buzzer.
- Relay-based electrical supply control.
- Microcontroller-based automation.
- IoT-oriented energy monitoring system.

## Applications
- Residential electricity monitoring.
- Smart energy management systems.
- Electricity theft detection.
- Industrial and commercial power monitoring.

## Project Objective
To develop a cost-effective and intelligent energy monitoring system that helps improve electricity usage monitoring, identify suspicious consumption patterns and support efficient energy management.

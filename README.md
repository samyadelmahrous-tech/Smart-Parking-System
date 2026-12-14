# Smart-Parking-System
ATmega32-based Smart Parking System using IR sensors, Servo Motor and LCD.
# Smart Parking System

## Project Overview
The Smart Parking System is an embedded systems project based on the ATmega32 microcontroller. It is designed to automate parking management by detecting available parking slots and controlling the entrance gate automatically.

The system uses infrared (IR) sensors to detect vehicle occupancy, an LCD to display the number of available spaces, and a servo motor to control the parking gate.

## Features
- Detects the occupancy of four parking slots using IR sensors.
- Automatically counts available parking spaces.
- Displays the number of free slots on a 16x2 LCD.
- Controls the entrance gate using an SG90 servo motor.
- Automatically opens the gate when a parking space is available.
- Prevents vehicle entry when the parking area is full.
- Uses green and red LEDs to indicate parking availability.

## Hardware Components
- ATmega32 Microcontroller
- 6 IR Obstacle Sensors
- SG90 Servo Motor
- 16x2 LCD Display
- Green LED
- Red LED
- Resistors
- 5V Power Supply

## Pin Configuration

| Component | ATmega32 Pin |
|---|---|
| Slot IR Sensors | PA0 – PA3 |
| Entry IR Sensor | PB0 |
| Gate-Clear IR Sensor | PB1 |
| LCD RS | PC0 |
| LCD EN | PC1 |
| LCD Data (D4–D7) | PC2–PC5 |
| Servo Motor | PD5 (OC1A) |
| Green LED | PD0 |
| Red LED | PD1 |

## Software & Development Tools
- Embedded C
- Microchip Studio / AVR-GCC
- AVR Libc
- ATmega32 Microcontroller

## System Operation
1. The IR sensors continuously monitor the four parking slots.
2. The ATmega32 calculates the number of available spaces.
3. The LCD displays the available parking spaces.
4. When a vehicle approaches the entrance, the system checks parking availability.
5. If a space is available, the servo motor opens the gate.
6. After the vehicle passes the gate sensor, the gate closes automatically.
7. If all parking spaces are occupied, the LCD displays "FULL" and the gate remains closed.

## Project Report
The complete technical documentation is available in the repository as `Smart_Parking_Report.docx`.

## Future Improvements
- Add an exit gate and exit detection system.
- Add a buzzer for audio notifications.
- Integrate Wi-Fi connectivity using ESP32 or ESP8266.
- Develop a mobile application to monitor parking availability.

## Academic Information
Higher Technological Institute (H.T.I.)

Department of Electronics & Electrical Communications Engineering

Course: Microprocessors

Supervisor: Prof. Mohamed Torad

## Project Team
- Youssif Ayman
- El-Sayed Hamada
- Mohamed Hassan
- Samy Adel

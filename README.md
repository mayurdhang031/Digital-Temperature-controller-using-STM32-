# Digital-Temperature-controller-using-STM32-


## Overview
This project implements a Digital Temperature Controller using the STM32F103C8T6 microcontroller. The system measures ambient temperature using an LM35 temperature sensor, displays the measured temperature on a 16×2 LCD, and automatically controls a relay when the temperature exceeds a predefined threshold.

---

## Features

- Temperature measurement using LM35
- 12-bit ADC of STM32
- 16×2 LCD display (4-bit mode)
- Automatic relay control
- BC547 transistor relay driver
- Flyback protection using 1N4007 diode
- Designed using KiCad 9
- Embedded C firmware

---

## Hardware Used

- STM32F103C8T6
- LM35 Temperature Sensor
- 16×2 LCD
- AMS1117-3.3 Voltage Regulator
- BC547 NPN Transistor
- 5V Relay
- 1N4007 Diode
- 8 MHz Crystal
- Push Button
- Capacitors
- Resistors

---

## Software Used

- KiCad 9
- Embedded C


---

## Working Principle

1. LM35 senses the ambient temperature.
2. STM32 reads the analog voltage using its 12-bit ADC.
3. Temperature is calculated in Embedded C.
4. Temperature is displayed on the LCD.
5. If the temperature exceeds the predefined threshold, the relay is activated.
6. When the temperature falls below the threshold, the relay is deactivated.

## Project Images

- Schematic
- PCB Layout
- 3D PCB View



## Future Improvements

- User-adjustable temperature setpoint
- Buzzer alarm
- UART monitoring
- Bluetooth/Wi-Fi connectivity
- Data logging

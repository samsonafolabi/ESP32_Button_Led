# ESP32 Button-Controlled LED

A beginner embedded systems project demonstrating how an ESP32 reads a physical button input and controls an LED output based on the input state.

## Project Overview

This experiment explores the relationship between physical inputs, firmware logic, and hardware outputs.

A push button is connected to GPIO 27, while an external LED is connected to GPIO 4.

When the button is pressed, the ESP32 detects the input and turns on the LED. When the button is released, the LED turns off.

## Hardware Components

- ESP32 development board
- Momentary push button
- LED
- 220 Ω current-limiting resistor
- Breadboard
- Jumper wires
- USB cable

## Circuit Connections

### Button — Input

| Button connection | ESP32   |
| ----------------- | ------- |
| One contact       | GPIO 27 |
| Opposite contact  | GND     |

The button is positioned across the breadboard's centre gap.

### LED — Output

| Component       | Connection     |
| --------------- | -------------- |
| GPIO 4          | 220 Ω resistor |
| Resistor        | LED anode (+)  |
| LED cathode (-) | GND            |

Both circuits share the ESP32's GND.

## How It Works

The project consists of two separate electrical connections managed by the ESP32.

**1. Button input**

The button is configured using `INPUT_PULLUP`, which activates the ESP32's internal pull-up resistor.

- Button released: GPIO 27 reads HIGH.
- Button pressed: GPIO 27 reads LOW.

**2. LED output**

GPIO 4 controls the external LED.

- HIGH: LED turns on.
- LOW: LED turns off.

**3. Firmware logic**

The ESP32 continuously reads the button state inside `loop()`.

If the input is LOW, the firmware sets GPIO 4 HIGH. Otherwise, it sets GPIO 4 LOW.

This demonstrates how firmware connects an input event to an output action.

## Concepts Explored

- GPIO input and output
- Digital HIGH and LOW states
- Internal pull-up resistors
- Active-low button logic
- `digitalRead()` and `digitalWrite()`
- Conditional statements
- Input-to-output control

## Project Demonstration

![ESP32 Button-Controlled LED](images/button-led-circuit.jpg)

## Source Code

See [`ESP32_Button_Led.ino`](ESP32_Button_Led.ino).

## Learning Outcome

Built a basic embedded control system in which a microcontroller reads a physical input, evaluates its state, and controls an external output.

This experiment introduced the fundamental relationship between sensing, processing, and acting in embedded systems.

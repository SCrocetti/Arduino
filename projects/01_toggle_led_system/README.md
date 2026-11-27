# 🔹 01 - Toggle LED System

[Read this README in Spanish (Español)](README.es.md)

### Overview
This project is a fundamental introduction to **GPIO (General Purpose Input/Output)** control. It demonstrates how to handle digital output (LED) and digital input (Tactile Switch) simultaneously to toggle the state of a system.

### Features
* **Continuous Blinking**: The LED toggles state at a fixed interval.
* **Input Control**: Pressing the button stops or resumes the blinking behavior.
* **Pull-down Configuration**: Uses a resistor to ensure a stable logic state when the button is open.

### Hardware Components
| Component | Quantity | Description |
| :--- | :--- | :--- |
| **Arduino Uno / Nano** | 1 | Main microcontroller |
| **LED** | 1 | Status indicator |
| **Resistor 220Ω** | 1 | Current limiter for the LED |
| **Resistor 10kΩ** | 1 | Pull-down resistor for the button |
| **Push Button** | 1 | Tactile switch for input |

> [!NOTE]
> For the complete part list, check the [BOM](./hardware/bom.md) in the hardware folder.

### Circuit Design
The LED is connected to a digital output pin, while the button is connected to a digital input pin with a pull-down resistor to ground.

![Schematic and Wiring Diagram](./media/circuit_schemma.png)

---

### Physical Assembly
This is the real-world wiring of the Arduino Uno, the push button and the LED using a breadboard for the current-limiting resistors.

![Physical Mounting](./media/mounting.jpeg)
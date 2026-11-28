# 🔹 02 - Relay DC Switching

[Read this README in Spanish (Español)](README.es.md)

## Overview
This project demonstrates **Power Isolation** using a mechanical relay. The Arduino controls the relay coil (5V), while the relay acts as a bridge to switch a high-voltage/high-current circuit (a 9V battery powering LEDs) safely.

## Features
* **Power Decoupling**: Separates the logic circuit (Arduino) from the load circuit (9V Battery).
* **Bistable Toggling**: Uses a tactile button to toggle the relay state.
* **Dual Status Indication**: Visual feedback for both Normally Closed (NC) and Normally Open (NO) states.

## Hardware Components
* **Arduino Uno / Nano** (1)
* **5V Relé Module** (1)
* **Tactil Pulsator** (1)
* **LEDs (Red/Green)** (2)
* **Batery 9V** (1)

> [!IMPORTANT]
> Detailed specifications and resistors values are available in the [BOM](./hardware/bom.md).

## Circuit Design
The Arduino triggers the relay coil via digital pin 7. The relay's Common (COM) pin is connected to the 9V battery positive terminal, switching power between the Red LED (NC) and Green LED (NO).

![Schematic and Wiring Diagram](./media/circuit_schemma.png)

## Physical Assembly
This is the real-world wiring of the Arduino Uno, the relay, the push button, and the LEDs, using a breadboard for the current-limiting resistors.

### Mounting Off
![Physical Mounting](./media/mounting_off.jpeg)
 
### Mounting On
![Physical Mounting](./media/mounting_on.jpeg)
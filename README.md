 ## Temperature Control with PIC16F877A

## Overview
Bachelor's thesis project (Electronics, University of Batna, May 2016). A small prototype of a temperature control system, similar to a simple air conditioning system.

## How it works
- The LM335 sensor measures the room temperature.
- The LCD displays the temperature.
- The PIC16F877A reads the temperature and compares it to a setpoint.
- When the temperature rises above the setpoint, a fan is turned ON to cool down.

## Demo
Warming the LM335 sensor (for example by touching it or bringing a heat source close to it) raises the temperature shown on the LCD and turns the fan ON.

## Hardware
- Microcontroller: PIC16F877A
- Temperature sensor: LM335
- Display: LCD
- Cooling: fan (motor)
- L293D motor driver IC
- Push buttons
- swith
- Crystal oscillator (clock for the microcontroller)
- Resistors and capacitors

## Future improvements
- Add heating: turn ON a lamp (used as a heater) when the temperature drops below a lower setpoint.

## Author
Amine Boudehane

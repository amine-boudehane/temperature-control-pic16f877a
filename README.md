 ## Temperature Control with PIC16F877A

## Overview
Bachelor's thesis project (Electronics, University of Batna, May 2016). A small prototype of a temperature control system, similar to a simple air conditioning system.
> **Note:** This is one of my early projects (2016). Photos of the complete prototype are not available. My later projects show more advanced work.


## How it works
The LM335 measures the temperature, the LCD displays it, and the PIC16F877A controls the fan speed with PWM through the L293D driver. The higher the temperature, the faster the fan.

| Temperature | PWM duty cycle | Fan speed |
|---|---|---|
| 0°C to 30°C | 0% | OFF |
| 30°C to 50°C | 50% | Medium |
| Above 50°C | More than 70% | High |

## Demo
Warming the LM335 sensor raises the temperature on the LCD. The fan starts above 30°C and speeds up above 50°C.

## Hardware
- Microcontroller: PIC16F877A
- Temperature sensor: LM335
- Display: LCD
- Cooling: fan (motor)
- L293D motor driver IC
- Push buttons
- switch
- Crystal oscillator (clock for the microcontroller)
- Resistors and capacitors

## Photos

### Figure 1: Temperature Control Circuit Diagram
<img width="496" height="229" alt="Fig 1 Temperature Control Circuit Diagram" src="https://github.com/user-attachments/assets/4af81267-de7c-4f18-838c-b7071a164e5e" />

### Figure 2: Motor OFF at Temperatures Between 0°C and 30°C
<img width="486" height="243" alt="Fig 2 Motor OFF at temperatures between 0°C and 30°C" src="https://github.com/user-attachments/assets/9e45b0cf-1706-42da-b526-60b4db900322" />

### Figure 3: Temperature Between 30°C and 50°C, Motor Running at 50% PWM Duty Cycle
<img width="490" height="252" alt="Fig 3 Temperature between 30°C and 50°C, motor running at 50% PWM duty cycle" src="https://github.com/user-attachments/assets/acd1ebd6-abfc-4212-9964-bdde4717ca8d" />

### Figure 4: Temperature Above 50°C, Motor Running at More Than 70% PWM Duty Cycle
<img width="503" height="302" alt="Fig 4 Temperature above 50°C, motor running at more than 70% PWM duty cycle" src="https://github.com/user-attachments/assets/87eed3ea-8c72-4783-90fc-8be867394df8" />

### Figure 5: PCB Layout (Proteus ARES)
<img width="398" height="248" alt="Fig 5 PCB Layout (Proteus ARES)" src="https://github.com/user-attachments/assets/98e35a01-8449-4b9c-adfc-e8e3d66fb1b4" />

### Wiring Diagram of PIC16F877A, LM335 Sensor and LCD
<img width="344" height="358" alt="Fig 6 wiring diagram of PIC 16F877A, LM335sensor and LCD" src="https://github.com/user-attachments/assets/b75e8908-f134-4632-970c-a2eb93085d71" />

## Future improvements
- Add heating: turn ON a lamp (used as a heater) when the temperature drops below a lower setpoint.

## Author
Amine Boudehane


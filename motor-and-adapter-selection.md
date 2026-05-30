# 8.1 MOTOR AND POWER DISTRIBUTION SELECTION 

---

## DC GEAR MOTOR SELECTION (100 RPM)

Mass of robot (approx.)  
= 3 kg  

W = mg = 3 × 9.81 = 29.43 N  

Coefficient of friction  
μ = 0.1  

Net force required  
F = μW = 0.1 × 29.43 = 2.94 N  

Wheel radius  
r = 0.03 m  

Torque required  
T = F × r = 2.94 × 0.03 = 0.0882 N·m  

T = 0.9 kg·cm  

Factor of Safety (FOS = 3)  
T_final = 0.9 × 3 = 2.7 kg·cm  

---

### MOTOR SELECTION

Required torque = 2.7 kg·cm  

Selected motor:  
- 100 RPM DC geared motor (×4)  
- Torque rating = 3–5 kg·cm  

---


## Power Distribution / Battery Selection

## Main Battery (8.4V Li-ion)

Battery Voltage:

V = 8.4V

Used For:
- ESP32 Development Board
- L298N Motor Driver Module
- Four DC Geared Motors

Motor Current per Motor:

I = 0.6A

Total Current:

I_total = 4 × 0.6

I_total = 2.4A

Power Required by Motors:

P = V × I

P = 8.4 × 2.4

P = 20.16W

Selected Supply:
- 8.4V Rechargeable Li-ion Battery Pack

---

## Water Pump Power Supply

Pump Rating:
- 9V DC Water Pump

Power Source:
- 9V Battery

Pump Switching:
- Controlled through relay/transistor circuit from ESP32

Selected Supply:
- 9V Battery

---

## Power Architecture

- 8.4V Li-ion Battery → ESP32 (through voltage regulation)
- 8.4V Li-ion Battery → L298N Motor Driver
- 8.4V Li-ion Battery → Four DC Geared Motors
- 9V Battery → Water Pump
- ESP32 Control Signal → Relay/Transistor Driver → Water Pump

---

## Final Component Selection

| Component | Selection |
|------------|------------|
| Microcontroller | ESP32 |
| DC Gear Motor | 100 RPM (×4) |
| Battery 1 | 8.4V Li-ion Rechargeable Battery |
| Battery 2 | 9V Battery |
| Water Pump | 9V DC Pump |
| Motor Driver | L298N |

---

## Conclusion

The robot uses an 8.4V Li-ion battery as the main power source for the ESP32, motor driver, and four DC geared motors. A separate 9V battery powers the water pump. This arrangement improves power stability and ensures reliable operation of the firefighting robot.




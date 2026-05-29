# Motor and Adapter Selection

## 7.1 MOTOR SIZING CALCULATIONS

**Weight and Force:**
Total weight = 1.5 kg
Total Force (F) = m * g = 1.5 * 9.81 = 14.715 N
Force per motor (F_m) for 4 motors = 14.715 / 4 = 3.67875 N

**Torque Required:**
Wheel radius (r) = 4 cm / 2 = 0.02 m
Torque (T) = F_m * r = 3.67875 * 0.02 = 0.0736 N-m

THEREFORE:- THE MOTOR SELECTED IS A 100 RPM BO MOTOR WHICH CAN PRODUCE ADEQUATE TORQUE (~0.074 N-m).

**Power Calculation:**
Angular velocity (w) = (2 * pi * N) / 60 = (2 * 3.1416 * 100) / 60 = 10.47 rad/s
Power per motor (P) = T * w = 0.0736 * 10.47 = 0.77 W
Total Power for 4 motors = 4 * 0.77 = 3.08 W

---

## 7.2 ADAPTER AND BATTERY CALCULATIONS

**Current Consumption:**
Current per BO motor = 0.25 A
Total motor current = 4 * 0.25 = 1.0 A
Water pump current (9V DC) = 0.5 A
Total current (I_total) = 1.0 + 0.5 = 1.5 A

**Adapter Selection:**
Safety factor = 1.25
Required current rating = 1.25 * 1.5 = 1.875 A

BASED ON THE CURRENT CALCULATIONS, A 9V-2A ADAPTER (OR A BATTERY PACK CAPABLE OF AT LEAST 2A CONTINUOUS DISCHARGE) IS SUITABLE TO RUN THE MOTORS AND PUMP.
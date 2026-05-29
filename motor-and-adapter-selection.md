# Motor and Adapter Selection

## 7.1 MOTOR SIZING CALCULATIONS

### X-AXIS MOTOR CALCULATIONS (Longitudinal Propulsion):

Mass of the acrylic base plate (half allocation) = 114 gms

Mass of drive motors (2 x BO motors) = 60 gms

Mass of wheels (2 x wheels) = 30 gms

Mass of battery pack allocation = 100 gms

Mass of hardware and payload allocation = 446 gms

Total weight = 750 gms

Total Force = 0.75 kg * 9.81 m/s² = 7.3575 N

Required driving torque per axis (at 0.02 m wheel radius) = 7.3575 * 0.02 = 0.14715 N-m = 147.15 N-mm

Torque shared between 2 motors per axis = 147.15 / 2 = 73.575 N-mm

TOTAL TORQUE (INCLUDING F.O.S = 1.5) = 73.575 * 1.5 = 110.36 N-mm

**THEREFORE:- THE MOTOR SELECTED IS 100 RPM BO MOTOR WHICH PRODUCES A TORQUE OF ~0.074 N-m (74 N-mm) PER MOTOR AND HAS A CURRENT RATING OF 250mA**

---

### Y-AXIS MOTOR CALCULATIONS (Lateral / Steering Propulsion):

Mass of the acrylic base plate (half allocation) = 114 gms

Mass of drive motors (2 x BO motors) = 60 gms

Mass of wheels (2 x wheels) = 30 gms

Mass of battery pack allocation = 95 gms

Mass of nuts and bolts (w/ nylon caps) = 15 gms

Mass of hardware and payload allocation = 436 gms

Total weight = 750 gms

Total Force = 0.75 kg * 9.81 m/s² = 7.3575 N

Required driving torque per axis (at 0.02 m wheel radius) = 7.3575 * 0.02 = 0.14715 N-m = 147.15 N-mm

Torque shared between 2 motors per axis = 147.15 / 2 = 73.575 N-mm

TOTAL TORQUE (INCLUDING F.O.S = 1.5) = 73.575 * 1.5 = 110.36 N-mm

**THEREFORE:- THE MOTOR SELECTED IS 100 RPM BO MOTOR WHICH PRODUCES A TORQUE OF ~0.074 N-m (74 N-mm) PER MOTOR AND HAS A CURRENT RATING OF 250mA**

---

### Z-AXIS MOTOR CALCULATIONS (Water Pumping System):

TOTAL MASS TO BE LIFTED / PUMPED = 150 gms (Water Pump Motor Weight)

TOTAL OPERATING VOLTAGE = 9V DC

Estimated continuous current draw = 500mA (0.5A)

**THEREFORE:- THE MOTOR SELECTED IS 9V DC WATER PUMP MOTOR WHICH CAN DISCHARGE WATER EFFICIENTLY AT THE REQUIRED VOLTAGE**

---

## 7.2 ADAPTER CALCULATIONS:

### ADAPTER SELECTION:

TOTAL CURRENT VALUE = (4 motors * 0.25A) + 0.5A (Pump) = 1.5A

TOTAL CURRENT WITH SAFETY FACTOR = 1.5A * 1.25 = 1.875A

**BASED ON THE POWER VALUE CALCULATIONS A 9V-2A ADAPTER (OR A 3x 3.7V LI-ION BATTERY PACK WITH 2A DISCHARGE CAPABILITY) IS SUITABLE TO RUN THE MOTORS.**
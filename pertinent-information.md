## Pertinent Information Gathering: Autonomous Fire Fighting Robot

### 1. Introduction & Need Statement
The objective is an autonomous system to extinguish small-scale fires. The solution is an IR-guided Autonomous Rover.

### 2. Review of Existing Projects

| Sl. No. | Electronics | Mechanical | Mechanism | Links |
|:---|:---|:---|:---|:---|
| 1 | Arduino, Flame Sensors, Pump | 2WD Chassis, DC Motors | 3 IR sensors detect fire; Pump extinguishes. | [Link 1](https://bit.ly/3IR-fire) |
| 2 | DPDT Switches, Transformer | 4WD Chassis, DC Pump | Manual wired system with joystick switches. | [Link 2](https://bit.ly/manual-fire) |
| 3 | Nano, ESP32-CAM, nRF24L01 | 4WD Chassis, Camera | ESP32-CAM streams live video to operator. | [Link 3](https://bit.ly/video-fire) |
| 4 | Mega, L298N, 6 Sensors | 4WD Plywood Chassis | 360-degree sensor coverage for fire. | [Link 4](https://bit.ly/360-fire) |

### 3. Proposed Design & Components

* **Arduino UNO:** The brain of the project.
* **IR Flame Sensors:** Detects heat/flame.
* **Motor Driver (L298N):** Powers the wheels.
* **Submersible Pump:** Discharges water.

### 4. Cost Estimation
* **Total Estimated Cost: ~₹1,650 INR**
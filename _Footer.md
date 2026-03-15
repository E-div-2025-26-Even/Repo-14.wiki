****Pertinent Information Gathering: Autonomous Fire Fighting Robot
1. Introduction & Need Statement
The primary objective of this project is to address the need for an autonomous system capable of extinguishing small-scale fires without human intervention. Currently, existing solutions range from static, localized systems (like ceiling-mounted, heat-sensitive sprinklers) to large-scale, human-operated machinery (like the commercial Thermite RS3 remote vehicles used by fire departments). There are also automated extinguisher balls that burst upon reaching high temperatures. For this project, the direct solution to our need statement is an IR-guided Autonomous Rover.

2. Research Methodology & Information Sources
To gather comprehensive and pertinent data on existing DIY fire-fighting robots and commercial products, a multi-tiered search was conducted.

Sources Searched: Academic journals, maker portals (Instructables, Arduino Forum), and YouTube video demonstrations. Local hobbyist electronics shops were also surveyed to verify part availability.

Recency of Information: Care was taken to ensure the information collected is highly relevant to current technologies. All referenced projects utilize standard, modern microcontrollers (such as Arduino and ESP32) and sensors that are currently standard in university-level robotics labs.

3. Review of Existing Projects & Mechanisms
A review of existing DIY projects and public designs provided significant insight into the standard mechanisms, kinematics, and electronic logic used to detect and suppress fires.

Table 1: Information Collected by Various Sources

Sl. No.	Components (Electronics)	Components (Mechanical)	Mechanism / Working Principle Identified	Links
1	Arduino UNO, Flame Sensors, L293D Driver, Mini Water Pump	2WD Acrylic Chassis, DC Gear Motors, SG90 Servo Motor	3 IR sensors detect fire direction (left, right, center). The Arduino processes signals and uses the L293D to drive the chassis toward the flame. A servo sweeps the pump nozzle to extinguish it.	Instructables Link
2	DPDT Switches, 24v Transformer	4WD Chassis, DC Submersible Pump, Directional Servos	A manually controlled wired/RF system. The operator uses a custom remote controller with joystick switches to drive the robot and manually aim the water spreading system.	Instructables Link
3	Arduino Nano, ESP32-CAM, nRF24L01 Radio Module	4WD Chassis, Camera Gimbal Mount	Uses an ESP32-CAM to stream live video to an operator. The operator controls the robot remotely using an nRF24L01 radio module, triggering the pump only when a fire is visually confirmed via camera.	Arduino Hub Link
4	Arduino Mega, L298N Motor Driver, 6 Flame Sensors, 5V Relay	4WD Heavy Plywood Chassis, Heavy Duty Wheels	Uses 6 flame sensors for 360-degree coverage. The Mega aligns the robot perfectly with the heat source. A relay module acts as an electronic switch to safely turn on the high-current 12V water pump.	Instructables Link
Table 1. Summary of reference projects detailing the components and working principles of fire-fighting prototypes.

4. Proposed Design & Required Components
Based on the literature review, building a reliable prototype will require the following distinct parts:

Microcontroller (Arduino UNO): The "brain" of the project. It reads the inputs from the sensors, processes the logic, and sends output signals to the motor drivers.

IR Flame Sensors: These sensors detect the specific infrared light wavelengths (usually between 760nm - 1100nm) emitted by a flame.

Motor Driver (L298N): Microcontrollers cannot provide enough current to drive motors directly. The L298N takes the low-current logic signal and acts as a heavy-duty switch to provide high-current power from the battery to the wheels.

Mini DC Submersible Pump & Relay Module: A 5V pump used to shoot water. Because pumps draw a lot of power, a 5V Relay Module is used to isolate the pump's power circuit from the delicate Arduino circuit.

Servo Motor (SG90): A motor capable of precise angular rotation (0 to 180 degrees). It is used to mount the water hose and "sweep" the water back and forth over the fire.

Mechanical Chassis: An acrylic or aluminum frame, DC gear motors, and wheels to provide mobility.

5. Market Observations & Feasibility Hints
Observing the available resources in local markets and college labs yielded these helpful design hints:

Chassis Kits: Local electronics shops sell pre-cut 2WD and 4WD acrylic chassis kits. Hint: Buying a kit is much more structurally sound and time-efficient than fabricating one from scratch.

Aquarium Tubing: Hardware stores sell cheap silicone tubing for fish tanks. Hint: This tubing perfectly fits the nozzle of standard 5V submersible hobby pumps.

3D Printing: The college lab has a 3D printer. Hint: We can 3D print a custom mount to securely attach the water nozzle to the servo motor gear, preventing it from snapping off under water pressure.

Sensor Blind Spots: When testing an IR sensor in a brightly lit room, sunlight triggered false positives. Hint: We must calibrate the sensor potentiometers or add a small physical "hood" over the sensors to isolate them from ambient light.

Waterproofing: Working with water near exposed batteries is a major hazard. Hint: We must house the electronics in a waterproof project box to prevent short circuits if the suppression system leaks.

6. Cost Estimation
Based on local and online electronics vendors, the estimated cost for this prototype is highly affordable:

Microcontroller / Arduino UNO Clone: ₹400

L298N Motor Driver: ₹150

3x IR Flame Sensors: ₹150

2WD Chassis Kit (Motors + Wheels): ₹350

5V Submersible Pump + Relay + Tubing: ₹200

SG90 Servo Motor: ₹100

Batteries (18650 x2) & Holder: ₹300

Total Estimated Cost: ~₹1,650 INR

7. References
[1] Instructables, "DIY Arduino Fire Fighting Robot: Build Your Own Automated Fire Rescue System," Instructables.com. [Online]. Available: https://www.instructables.com/DIY-Arduino-Fire-Fighting-Robot-Build-Your-Own-Aut/

[2] Instructables, "Make a Cheap Fire Fighting Robot at Home," Instructables.com. [Online]. Available: https://www.instructables.com/Make-a-Cheap-Fire-Fighting-Robot-at-Home/

[3] P. Chandrabhanu, "Fire-Fighting Robot with Remote Control + Video transmitting," Arduino Project Hub, Jul. 03, 2024. [Online]. Available: https://projecthub.arduino.cc/pipisara_c/fire-fighting-robot-with-remote-control-video-transmitting-1a9b00

[4] Instructables, "Autonomous Fire Fighting Robot With Self Finding Flames," Instructables.com. [Online]. Available: https://www.instructables.com/Autonomous-Fire-Fighting-Robot-With-Self-Finding-F/
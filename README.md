
# Leila Elmatri - Engineering Portfolio

Biomedical Engineering undergraduate at the University of Kent, with interests in software, robotics, embedded systems, sensing and medical devices.
This portfolio showcases projects in robotics, signal processing, machine learning, embedded software, PCB design and simulation, from university projects to industry work.

## Industry Experience

### Research and Data Analysis Intern, LHUSTEK, Lokman Hekim University
July 2 2026 to July 31 2026
([view project](EMG%20gesture%20classification/))

- Built an EMG gesture classification pipeline in Python(pandas, NumPy, scikit-learn),decoding hand gestures from surface EMG signals using the public Ninapro DB1 dataset as a first step towards myoelectric prosthetic control 
  - Random Forest reached 97.92% accuracy on a single subject, confirmed at 95.36% ± 2.44% with 5 fold cross-validation
  - Tested on an unseen subject, where accuracy dropped to 67%, and analysed whether this came from inter subject variability or data scarcity
- Contributed to a comparative research report benchmarking the Vital Simulation Center against internationally accredited simulation centres (WISER, SIMS, CAMES)
- Wrote a blog post for LHUSTEK on biomedical engineering entrepreneurship, covering idea validation, medical device regulation (EU MDR, UK UKCA/MHRA, Turkey TITCK) and commercialisation
- Skills: Python, scikit-learn, signal processing, machine learning, research and benchmarking, medical device regulation, technical writing

### Research Intern,University of Kent 
December 2024 to February 2025
[View project](Capacitive%20cell%20growth%20sensor/)

- Designed a 3-finger interdigitated electrode capacitive sensor on a polyimide Petri dish base to monitor human cell growth
- Ran electrostatic simulations in CST Studio Suite with adaptive meshing, extracting the electric field, potential distribution and capacitance matrix
- Compared electrode finger width, height and gap, with the final design giving a mutual capacitance of about 35 pF
- Printed the design in conductive ink using a Voltera V-One direct-write PCB printer
- Skills: CST Studio Suite, electrostatic simulation, sensor design, printed electronics

## Projects

### Bipedal Walking Robot: Walking, Towing and Squatting
[View project](Bipedal%20robot/)

Second year team project (team of four). A 6-servo bipedal robot controlled by an M5StickS3 (ESP32-S3), able to walk, tow a weighted sled, and squat while holding a load.

- My role: robot kinematics and movement
- Implemented inverse kinematics for the walking gait, modelling each leg as a two-link chain
- Wrote and tuned the walking gait and squatting routine, changing one parameter at a time and logging each trial
- Improved squat depth from 3.5 cm to 4.5 cm, holding 1.35 kg in the weight holder
- Team result: towing increased from 200 g to 1 kg, controlled from a WiFi web interface hosted on the robot
- Tools: Arduino/C++, M5StickS3, I2C servo control, Fusion 360

### Mechanical Hand Gripper with Force Sensing
[View project](mechanical_gripper_system.ino/)

Individual first year project. A servo-driven gripper with a force sensor, OLED display, buzzer warning and Bluetooth control from an Android device.

- Designed the PCB schematic and layout, mounted onto the back of the gripper
- Designed the gripper arms and full assembly in Fusion 360
- Wrote the Arduino code for the main version and the Bluetooth version
- Tools: Arduino/C++, PCB design, Fusion 360, Bluetooth

## Upcoming Projects

### Tuning UHF RFID Antennas with Hydrogels for Wearable Devices

Final year project, University of Kent

The frequency an RFID antenna works at depends on the materials around it, making it a challenge for wearable devices that sit close to the body. Hydrogels are soft and mostly water, they suit wearables but also have a strong effect on an antenna. Changing how they are made could be a way to control that effect. This project will measure the dielectric properties of alginate hydrogels across a range of frequencies and use the results to tune a UHF RFID antenna to the 865 to 868 MHz band.
- Simulate UHF RFID antennas (865 to 868 MHz) in CST Studio Suite
- Measure the dielectric properties of alginate hydrogels across different frequencies using dielectric probes
- Use antenna equipment to test how the hydrogels affect antenna performance
- Areas: RF and antenna design, wearable devices, electromagnetic simulation, materials characterisation, wireless sensing
  
## Technical Skills

**Programming & Data Analysis**
Python, C++, MATLAB, R

**Libraries & Tools**
pandas, NumPy, scikit-learn

**Signal Processing & Machine Learning**
Biosignal processing (EMG), feature extraction, Random Forest, SVM, cross-validation

**Robotics**
Inverse kinematics, gait design, servo control

**Design & Simulation**
Fusion 360, COMSOL Multiphysics, CST Studio Suite

**Embedded Systems**
Arduino, ESP32, M5Stack, PCB design, sensors, I2C, Bluetooth, WiFi, IoT

**Biomedical Engineering**
Medical device design, biosignal processing, biomechanics, medical device regulation

## Career Interests

- Software engineering and infrastructure
- Robotics and automation
- AI and machine learning for engineering, especially applying it to sensor data, signal processing and robotic control
- Embedded systems and sensing
- Medical devices
- General engineering roles in design, testing and development

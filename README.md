# Java-Based-Obstacle-Detection-System- 

#  Obstacle Detection Robot using Arduino & Ultrasonic Sensor

##  Overview
This project demonstrates an autonomous obstacle detection and avoidance system using Arduino UNO and ultrasonic sensors (HC-SR04). The system detects obstacles in real-time and automatically controls motor movement to avoid collisions.

---

##  Technologies Used
- Arduino UNO / Nano
- Ultrasonic Sensor (HC-SR04)
- L293D Motor Driver
- Java (for logic integration - optional mention)
- Embedded C (Arduino IDE)

---

##  Features
- Real-time obstacle detection using ultrasonic sensor  
- Automatic movement control (forward, stop, reverse)  
- Distance-based decision-making logic  
- Motor control using L293D driver  

---

##  Working Logic
1. Ultrasonic sensor sends signals and receives echo  
2. Distance is calculated using time delay  
3. If distance > threshold → move forward  
4. If obstacle detected → stop → reverse → change direction  

---

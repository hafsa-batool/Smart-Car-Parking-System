# Automated Car Parking System with Fire Detection

## 📌 Project Overview
An **IoT-based automated car parking system** with integrated fire detection. The system manages vehicle entry/exit using IR sensors and a servo motor, while continuously monitoring for fire hazards. Real-time status is displayed on an LCD screen with audible alerts for emergencies.

This project was developed as a **Semester Project - Fall 2024** for the course **DLCA (Digital Logic and Computer Architecture)**.

---

## 🎯 Objective
The primary goal of this project is to design a car parking system that is:
- **Efficient** in managing vehicle access (entry/exit)
- **Safe** with integrated fire detection mechanism
- **Automated** with minimal human intervention
- **Cost-effective** for urban parking solutions

---

## 🚀 Key Features

### Automated Access Control
- **IR Sensors:** Detect vehicles approaching entry and exit points
- **Servo Motor:** Controls barrier gate (opens/closes automatically)
- **LCD Display:** Shows real-time system status and slot availability

### Fire Detection System
- **Fire Sensor:** Continuously monitors parking environment for fire hazards
- **Buzzer Alert:** Audible alarm activates when fire is detected
- **Emergency Protocol:** Automatically halts vehicle access during emergencies

### Benefits
- ✅ Reduces manual intervention
- ✅ Enhances safety through rapid hazard response
- ✅ Minimizes parking congestion
- ✅ Ideal for urban parking lots and smart cities

---

## 🛠️ Hardware Components

| Component | Purpose | Quantity |
|-----------|---------|----------|
| Arduino Uno | Main microcontroller (control unit) | 1 |
| LCD Display with I2C Module | Show system status and alerts | 1 |
| IR Sensors | Detect vehicle at entry/exit | 2 |
| Fire Sensor | Monitor fire hazards | 1 |
| Servo Motor | Operate barrier gate | 1 |
| Jumper Wires | Circuit connections | 1 pack |
| Breadboard | Prototyping and circuit assembly | 1 |

---

## 🔌 Circuit Connections

| Component | Pin Connection |
|-----------|----------------|
| **LCD Display** | |
| VCC (Blue) | 5V |
| GND (Green) | GND |
| SDA (Purple) | A4 |
| SCL (White) | A5 |
| **Servo Motor** | |
| VCC | 5V |
| GND | GND |
| Signal | Digital Pin 4 (PWM) |
| **IR Sensor 01** | |
| VCC (Red) | 5V |
| GND (Orange/Yellow) | GND |
| Signal | Digital Pin 2 (PWM) |
| **IR Sensor 02** | |
| VCC (White) | 5V |
| GND (Black/Brown) | GND |
| Signal | Digital Pin 3 (PWM) |
| **Fire Sensor** | |
| VCC (Orange) | 5V |
| GND (Yellow) | GND |
| Signal | Analog Pin A0 |
| **Buzzer** | |
| Positive | Digital Pin 13 |
| Negative | GND |

---

## 📂 System Workflow

### Parking Management
1. IR Sensor detects vehicle at entry
2. Servo motor opens the barrier gate
3. Vehicle enters parking
4. IR Sensor at exit detects vehicle leaving
5. Servo motor opens gate for exit

### Fire Detection
1. Fire sensor continuously monitors environment
2. If fire detected:
   - Buzzer activates (audible alert)
   - LCD displays "FIRE ALERT!"
   - System halts vehicle access
   - Emergency protocol initiated

---

## 📂 Project Files
Smart-Car-Parking-System/
├── arduino-code/
│ ├── main.ino
│ └── libraries/
├── docs/
│ ├── Project_Report.pdf
│ ├── Circuit_Diagram.png
│ └── Presentation.pptx
└── README.md

text

---

## 🚀 How to Run

### 1. Hardware Setup
- Connect components as per circuit diagram above
- Ensure all connections are secure

### 2. Software Setup
- Install **Arduino IDE**
- Install required libraries (LiquidCrystal_I2C, Servo)
- Connect Arduino Uno to PC via USB

### 3. Upload Code
- Open `main.ino` in Arduino IDE
- Select Board: **Arduino Uno**
- Select Port: (COM port)
- Click **Upload**

### 4. Power On
- System will start automatically
- LCD will display "System Ready"
- Sensors will begin monitoring

---

## Circuit Diagram
<img width="1280" height="609" alt="image" src="https://github.com/user-attachments/assets/c21889a4-aeec-4a57-bb8c-1ba2a7b1c714" />



## 🎓 Skills Demonstrated
- ✅ Embedded Systems Programming (Arduino)
- ✅ IoT Integration
- ✅ Sensor Interfacing (IR, Fire, Ultrasonic)
- ✅ Servo Motor Control
- ✅ LCD Display Programming
- ✅ Circuit Design & Prototyping
- ✅ Team Collaboration
- ✅ Real-Time System Design

---

## 👩‍💻 Author (Repository Owner)

**Hafsa Batool**
- GitHub: [github.com/hafsa-batool](https://github.com/hafsa-batool)
- LinkedIn: [linkedin.com/in/hafsa-batool-353b942b2](https://linkedin.com/in/hafsa-batool-353b942b2)

---

## ⭐ Show Your Support
If you found this project helpful, please give it a ⭐ on GitHub!

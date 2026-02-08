# ☀️ Dual-Axis Solar Tracker (Simulink Model)

## 📌 Project Overview
The **Dual-Axis Solar Tracker** is a control-system–based model designed to **maximize solar energy output** by continuously adjusting the orientation of a solar panel along **both horizontal (azimuth) and vertical (elevation) axes**.

The system uses **sensor feedback, actuator dynamics, and control logic** to track the sun’s position throughout the day.  
The complete system is **modeled and simulated in MATLAB Simulink** to evaluate tracking accuracy, system stability, and energy yield over a full day.

---

## 🎯 Objectives
- Maximize solar energy capture using dual-axis tracking  
- Model realistic solar panel dynamics  
- Implement motor and gear system behavior  
- Simulate real-world operation over a 24-hour period  
- Analyze system performance using control-system principles  

---

## 🧠 Tools & Technologies
- MATLAB
- Simulink
- Control Systems Modeling
- Mechatronic System Simulation
- Sensor-based Feedback Control

---

## ⚙️ System Description

### 🔧 Solar Panel Dynamics
The solar panel is modeled as a rigid mechanical body with inertia, damping, and gravitational effects.  
Its motion is controlled independently along two axes to ensure optimal alignment with the sun.

### ⚡ Actuation & Control
- Electric motors drive panel rotation
- Gear reduction increases torque and precision
- Motor electrical and mechanical dynamics are fully modeled
- Feedback control ensures smooth and accurate tracking

---

## 📐 Model Parameters

### 🌞 Solar Panel Specifications
| Parameter | Value |
|--------|------|
| Mass (m) | 50 kg |
| Width (w) | 1.04 m |
| Length (l) | 1.4 m |
| Damping Constant (Kd) | 5 N·m/(rad/s) |
| Inertia (J) | 8.6 kg·m² |

---

### ⚙️ Motor Specifications
| Parameter | Value |
|--------|------|
| Back EMF Constant (Kf) | 0.07 V/(rad/s) |
| Torque Constant (Kt) | 0.07 N·m/A |
| Inductance (L) | 1e-5 H |
| Resistance (R) | 10 Ω |
| Gear Ratio (Kg) | 2000 |

---

### ⏱ Simulation Parameters
| Parameter | Value |
|--------|------|
| Stop Time | 86400 seconds (24 hours) |

---

## ▶️ Running the Model

1. Install **MATLAB and Simulink**
2. Clone or download this repository
3. Open the Simulink model file in MATLAB
4. Set the solar panel and motor parameters as listed above
5. Set simulation **Stop Time = 86400**
6. Run the simulation
7. Observe panel tracking behavior and system response

---

## 📊 Expected Outcomes
- Continuous solar panel alignment with sun position  
- Improved energy harvesting compared to fixed panels  
- Stable motor and panel dynamics  
- Realistic long-duration system behavior  

---

## 🌍 Applications
- Solar power plants  
- Renewable energy systems  
- Smart energy management  
- Mechatronics and control-system education  
- Research on solar tracking optimization  

---

## 🧩 Skills Demonstrated
- Control system modeling  
- Mechatronic system design  
- Motor dynamics and gear modeling  
- Long-duration simulation analysis  
- MATLAB & Simulink proficiency  

---

## 👨‍💻 Author
**Jomon George Reji**  
MSc Mechatronics & Cyber Physical Systems  

---

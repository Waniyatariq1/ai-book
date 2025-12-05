---
id: chapter-2-robot-hardware
title: Robot Hardware
sidebar_label: Chapter 2
sidebar_position: 2
---

# Robot Hardware

Robots need **hardware** to see, move, and act. Think of it like a human body:

- **Sensors** → eyes, ears, touch  
- **Motors** → muscles  
- **Brain / Computer** → controls actions  

---

## 1. Sensors — The Robot’s Eyes and Ears

Robots use sensors to understand their environment:

- **Cameras (RGB)** → see colors and shapes  
- **Depth Camera (RealSense D435i)** → measure distance  
- **LiDAR** → create a 3D map  
- **IMU** → detect balance and movement  
- **Force Sensors** → detect pressure in hands/feet  

---

## 2. Motors — The Robot’s Muscles

Motors help the robot move:

- **Servo Motors** → simple movements (arms, hands)  
- **BLDC Motors** → strong, smooth motion (legs, larger robots)  
- **Linear Actuators** → push/pull motion  

Motors follow commands from the robot brain to perform tasks.

---

## 3. Robot Brain — The Computer

The robot brain processes sensor data and controls motors:

- **Jetson Orin Nano / NX** → small, edge computer for real robots  
- **High-End PC with RTX GPU** → used for simulations and AI training  

---

## 4. Communication & Power

- **Communication:** ROS 2 uses Wi-Fi or Ethernet to send data between brain, sensors, and motors  
- **Power:** Batteries provide energy; voltage regulators and safety circuits keep robots safe  

---

## Summary

A robot works like a human:

- **Sensors** → eyes/ears  
- **Motors** → muscles  
- **Brain** → decision maker  

Next, we will learn **ROS 2**, the software that lets the robot’s brain control its body.


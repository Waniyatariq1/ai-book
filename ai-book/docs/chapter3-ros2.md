---
id: chapter-3-ros2
title: ROS 2 Basics
sidebar_label: Chapter 3
sidebar_position: 3
---

# ROS 2 Basics

**ROS 2 (Robot Operating System 2)** is the software that lets robots **think and act**.  
Think of it as the robot’s **nervous system**.

---

## 1. What ROS 2 Does

ROS 2 helps robots:

- Read sensor data (cameras, LiDAR, IMU)  
- Send commands to motors  
- Communicate between different parts of the robot  
- Run AI models for perception and decision-making  

---

## 2. Key Concepts

### **Nodes**
- Small programs that do one job  
- Example: a camera node reads images  

### **Topics**
- Channels to share information between nodes  
- Example: camera node sends images on the “camera topic”  

### **Services**
- Nodes can request something and get a response  
- Example: “Move arm to position X” → “Done”  

### **Actions**
- Like services, but for tasks that take time  
- Example: “Walk to the door” → updates progress until done  

---

## 3. ROS 2 Workflow

1. Start ROS 2 nodes  
2. Share data via topics  
3. Control motors or actuators  
4. Add AI models to make decisions  

---

## 4. Why ROS 2 Matters

- Makes robot programming modular  
- Handles multiple sensors and motors easily  
- Works on **simulated and real robots**  
- Supports Python and C++  

---

## Summary

ROS 2 is the robot’s **brain software** that connects sensors, motors, and AI models.  
Next, we will learn **simulation** with Gazebo & Unity — creating a **digital twin** of the robot before using the real one.


---
id: chapter-10-robot-labs
title: Tips for Real Robots & Labs
sidebar_label: Chapter 10
sidebar_position: 10
---

# Tips for Real Robots & Labs

Building a real **Physical AI lab** can be expensive, but there are ways to start **small and practical**.

---

## 1. Workstations for Simulation

- **High-end PC with RTX GPU** → run Gazebo, Unity, Isaac Sim  
- Example: RTX 4070 Ti or higher  
- OS: Ubuntu 22.04 LTS  
- CPU & RAM: Intel i7 / 64GB for smooth simulation  

---

## 2. Edge Computing Kits

- **Jetson Orin Nano / NX** → run AI models on the robot itself  
- **Sensors:** RealSense camera, IMU, microphone  
- **Actuators:** Motors and servos for arms and legs  
- Affordable kit: ~$700 (Jetson + sensors + misc parts)  

---

## 3. Robots for Practice

### Budget Options
- Quadrupeds or robotic arms → practice ROS 2 & AI logic  
- Example: Unitree Go2 Edu (~$1,800)  

### Small Humanoids
- Table-top humanoids like Hiwonder TonyPi (~$600)  
- Learn movement and basic AI  

### Premium Humanoids
- Full biped robots like Unitree G1 (~$3,000–$16,000)  
- Can walk dynamically and run full AI stack  

---

## 4. Cloud-Based Labs (Optional)

- Use **AWS RoboMaker** or **NVIDIA Omniverse Cloud**  
- Train in the cloud, then deploy to local Jetson for real-time control  
- Reduces hardware cost but may add latency  

---

## 5. Tips for Beginners

- Start with **simulation only**  
- Use **small objects and mini robots**  
- Combine **ROS 2 + AI models** gradually  
- Keep a **logbook** of experiments and results  

---

## Summary

You can start **small and affordable**, then grow to advanced setups:  

- **Simulation first** → safe learning  
- **Edge kits** → run AI on robot  
- **Real robots** → test full Physical AI  
- **Cloud labs** → optional for expensive hardware  

With practice, you can build a **complete Physical AI lab** and deploy humanoid robots safely and effectively.

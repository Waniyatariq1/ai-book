---
id: chapter-9-capstone
title: Capstone Mini Project
sidebar_label: Chapter 9
sidebar_position: 9
---

# Capstone Mini Project — Simulated Humanoid

In this project, you will **combine everything** you learned:

- Robot hardware & sensors  
- ROS 2 control  
- Simulation in Gazebo/Unity  
- AI models for vision, voice, and action  
- Humanoid movement and planning  

---

## 1. Project Goal

Make a **simulated humanoid robot** that can:

1. Receive a **voice command**  
2. **Plan a path** to the object  
3. **Avoid obstacles** while moving  
4. **Pick up or interact** with the object  
5. **Report success** via speech or display  

Example command:  
> “Pick up the red cup on the table.”

---

## 2. Step-by-Step Workflow

1. **Listen:** Use microphone & Whisper to convert voice → text  
2. **Plan:** LLM translates text → sequence of actions  
3. **See:** Camera/depth sensors detect object  
4. **Move:** ROS 2 controls legs/arms  
5. **Pick:** Grasp object with hand/fingers  
6. **Report:** Say “Task completed”  

---

## 3. Tips for Success

- Start with **simulation only** (Gazebo/Unity)  
- Test each step individually before combining  
- Use **small objects** for safety in real robots  
- Log errors to debug movement and perception  

---

## Summary

This project shows **Physical AI in action**:

- Robot listens, sees, thinks, and acts  
- Uses AI, ROS 2, and sensors together  
- Bridges **simulation and real-world robotics**  

Next, we will learn **tips for building real robot labs** and affordable setups.  

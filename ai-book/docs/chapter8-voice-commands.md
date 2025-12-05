---
id: chapter-8-voice-commands
title: Voice & Language Commands
sidebar_label: Chapter 8
sidebar_position: 8
---

# Voice & Language Commands

Robots can understand **human voice and instructions** using AI models.  
This makes interacting with robots **easy and natural**.

---

## 1. Listening to Commands

- Use a **microphone** (USB or array like ReSpeaker)  
- Voice model (e.g., **OpenAI Whisper**) converts speech to text  
- Example: “Pick up the red box” → robot understands the words  

---

## 2. Understanding Commands

- Language models (LLMs like GPT) **translate words into actions**  
- Example:  
  - Command: “Clean the room”  
  - Robot plan:  
    1. Move forward  
    2. Pick up trash  
    3. Place in bin  

---

## 3. Combining with Vision

- Robot sees the object using **camera or depth sensors**  
- Confirms: “Is this the red box?”  
- Uses AI to identify and locate objects  

---

## 4. Executing Actions

- Robot uses **ROS 2 nodes** to control motors  
- Follows planned steps safely  
- Adjusts movement using **sensor feedback**  

---

## Summary

Voice & Language Commands let robots:

- **Listen** → understand instructions  
- **Think** → plan actions  
- **See & Act** → execute safely  

Next, we will do the **Capstone Mini Project** — using all these skills together in a simulated humanoid.  

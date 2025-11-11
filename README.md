🤖 SHIBU – AI Powered Robot Assistant
🧠 Smart Hybrid Intelligent Bot Unit

SHIBU is an autonomous multi-purpose robot that merges AI processing, real-time robotics control, and privacy-focused edge computing into one hybrid architecture.
It aims to bring affordable, customizable, and intelligent automation into everyday life.

🚩 Problem Statement

Modern smart robots like Samsung Ballie and Amazon Astro face challenges such as:

⚡ Latency & privacy issues from cloud-dependent AI

💡 Limited power in microcontroller-only systems

💰 High cost and complexity from AI accelerators

SHIBU bridges this gap with a low-cost hybrid architecture, enabling real-time, on-device intelligence for both enthusiasts and developers.

🎯 Project Goals

Develop a privacy-friendly, edge AI robot using Raspberry Pi 5

Enable local speech and vision-based automation

Maintain affordability and modular expandability

Create a learning platform for robotics and AI enthusiasts

⚙️ System Architecture
🧩 Core Components
Component	Role
Raspberry Pi 5	Central AI processor running local LLMs & Ollama optimizations
Arduino Mega	Motion and peripheral control based on AI commands
L298D Motor Drivers	Motor control for 4-wheel drive
VL53L0X ToF Sensor	Distance sensing for obstacle avoidance
GY-271 Compass	Direction and orientation feedback
1.3” OLED Display	Displays expressive feedback (eyes/emotions)
Microphone & Speaker	Voice command and response interface
🔄 Workflow Overview
🗣 Voice Processing

User gives a voice command

Audio is converted to text using Google Speech-to-Text (GSTT)

System searches for a matching command locally

If found → Execute task

If not → Query local LLM or Gemini API

Response is processed and executed through Arduino

🤖 Movement Control (Arduino)

Initializes motors, sensors, and OLED

Responds to commands like:

➡️ Forward / Backward / Stop

🧭 Compass-based rotation

📏 Distance detection

👁 Emotion display on OLED

🚀 Future Enhancements

🏪 Open-Source App Store: Share and install custom robot functions

🔋 Smart Power Management: Extend battery life efficiently

🧭 Additional Sensors: Improve perception and navigation accuracy

🧬 Custom Lightweight LLM: Faster local AI task handling

🏠 Scalable Use Cases: Household, industrial & healthcare applications

👥 Team Members
Name	Department	Role
Yuvaraj K	EEE	HW & SW Integrator
Harsha Naik	CSE	SW Builder
Asad	EEE	HW Architect
H. M. Suguresh	EEE	HW Architect
Bharath	EEE	HW Architect
🧩 Tech Stack

Hardware: Raspberry Pi 5, Arduino Mega, L298D, VL53L0X, GY-271, OLED Display
Software: Python, Arduino C++, GSTT API, Ollama LLM
AI Tools: Gemini API (fallback), Local inference optimization
Communication: UART, I2C, GPIO

🏁 Conclusion

SHIBU represents a step toward accessible, AI-driven robotics for everyone.
By combining edge AI, privacy, and open-source hardware, it opens new doors for autonomous, intelligent systems that learn and assist seamlessly.

💬 Acknowledgements

Special thanks to:

Hackathon organizers and jury for supporting innovation.

Our dedicated team for building SHIBU, a true multi-purpose companion bot.

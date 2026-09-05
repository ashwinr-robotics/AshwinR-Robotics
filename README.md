<div align="center">

<h1>
  <img src="https://media.giphy.com/media/hvRJCLFzcasrR4ia7z/giphy.gif" width="28">
  Hi, I'm Ashwin Ramesh
</h1>

<h3>Robotics & Automation Engineer · UAV Control Systems · ROS 2 · Embedded Hardware</h3>

<!-- Typing animation -->
<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&pause=1000&color=A78BFA&center=true&vCenter=true&width=800&lines=Building+robots+that+think+and+move.;UAV+Control+%7C+ROS+2+%7C+Embedded+Systems.;Bridging+advanced+simulated+kinematics+with+real-world+hardware.;Open+for+freelance+%26+collaboration." alt="Typing SVG" />

<br/>

[![Email](https://img.shields.io/badge/Email-ashwinr.offhandles%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:ashwinr.offhandles@gmail.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Ashwin%20Ramesh-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ashwin-ramesh-b51647271)
[![GitHub](https://img.shields.io/badge/GitHub-ashwinr--robotics-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/ashwinr-robotics)

</div>

---

## 👋 About Me

I'm a final-year **Robotics & Automation Engineering** student based in Coimbatore, building real-world autonomous systems from the ground up — spanning hardware, firmware, physics simulations, and software.

I don't just simulate robots. I build their core architectures:
- 🚁 **Architecting custom UAV digital twins** in ROS 2 Jazzy and Gazebo Harmonic, writing 3-axis PID stabilization and dynamic motor mixing algorithms entirely from scratch.
- ⚡ **Designing custom hardware flight controllers** using ESP32-S3, bespoke ESCs, and FreeRTOS task scheduling for deterministic multi-rotor dynamics.
- 🤖 **Developing dual-brain embedded architectures** for a Humanoid AGV at **Balvion Technologies** — establishing seamless multi-core workflows for real-time robotic control.

Always eager to explore and bridge the gap between advanced simulated kinematics and real-world embedded deployment for UAV systems, and I'm actively open to freelance robotics/embedded projects.

---

## 🛠️ Tech Stack

<div align="center">

### Languages
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![C](https://img.shields.io/badge/C-A8B9CC?style=for-the-badge&logo=c&logoColor=black)

### Robotics & Embedded
![ROS2](https://img.shields.io/badge/ROS_2_Jazzy-22314E?style=for-the-badge&logo=ros&logoColor=white)
![Gazebo](https://img.shields.io/badge/Gazebo_Harmonic-FF6600?style=for-the-badge&logoColor=white)
![Raspberry Pi 5](https://img.shields.io/badge/Raspberry%20Pi%205-A22846?style=for-the-badge&logo=raspberrypi&logoColor=white)
![ESP32](https://img.shields.io/badge/ESP32-E7352C?style=for-the-badge&logo=espressif&logoColor=white)
![Arduino](https://img.shields.io/badge/Arduino-00979D?style=for-the-badge&logo=arduino&logoColor=white)
![PlatformIO](https://img.shields.io/badge/PlatformIO-F5822A?style=for-the-badge&logo=platformio&logoColor=white)

### Sensors & Hardware
![LiDAR](https://img.shields.io/badge/LiDAR-TF--Luna-6C3483?style=for-the-badge)
![IMU](https://img.shields.io/badge/IMU-MPU6050-2E86C1?style=for-the-badge)
![ESC](https://img.shields.io/badge/Custom_ESC-Integration-1ABC9C?style=for-the-badge)

### Tools
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![Linux](https://img.shields.io/badge/Linux_Ubuntu-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)

</div>

---

## 🚀 Featured Projects

### 🚁 Autonomous Custom UAV SITL Framework
> ROS 2 Jazzy · Gazebo Harmonic · URDF/Xacro · Custom Python Flight Controller

Architected a custom X-frame quadcopter digital twin, integrating precise mass, inertia, and rotor aerodynamics for rigorous Software-In-The-Loop (SITL) validation. Developed a custom flight controller node bypassing standard autopilot firmware to directly compute 3-axis PID stabilization and real-time motor mixing. Integrated `ros_gz_bridge` telemetry streams for ground-truth odometry, IMU, and 2D LiDAR data to establish closed-loop auto-leveling and dynamic targeting.

[![Repo](https://img.shields.io/badge/GitHub-ROS_2_UAV_SITL-181717?style=for-the-badge&logo=github)](https://github.com/ashwinr-robotics/ROS2-Custom-UAV-SITL)

---

### 🚁 Micro LiDAR Drone – Real-Time Autonomy Platform
> ESP32-S3 · MPU6050 · TF-Luna LiDAR · FreeRTOS · Custom ESC

Built a fully custom micro-drone from the ground up without off-the-shelf firmware. Designed a custom flight-control and ESC architecture (using SS14 diodes and A09T MOSFETs). Applied FreeRTOS dual-core task scheduling to isolate sensor acquisition from real-time motor-control workloads, integrating LiDAR for autonomous obstacle repelling and altitude stabilization.

[![Repo](https://img.shields.io/badge/GitHub-Micro_Drone_FC-181717?style=for-the-badge&logo=github)](https://github.com/ashwinr-robotics/Custom-Micro-Drone-FC)

---

### 🤖 OpenAMR – Industrial Autonomous Mobile Robot (Ongoing)
> ROS 2 · RViz2 · ros2_control · Differential Drive

Developing a modular, differential-drive mobile robot platform using ROS 2 to validate kinematics prior to physical hardware deployment. Integrating `ros2_control` hardware interfaces to establish a complete command-to-actuation pipeline, paving the way for wheel odometry, SLAM, and Nav2 stack integration.

[![Repo](https://img.shields.io/badge/GitHub-OpenAMR-181717?style=for-the-badge&logo=github)](https://github.com/ashwinr-robotics/OpenAMR)

---

## 💼 Experience

**Robotics R&D Intern — Balvion Technologies** *(Jan 2026 – Apr 2026)*
- Architected a **dual-brain control system** for a Humanoid AGV, isolating real-time motor/actuator control from high-level decision-making processes.
- Integrated and debugged microcontrollers, DC/servo motors, and embedded hardware for fail-safe robotic operation.
- Configured and optimized a custom Linux kernel for the embedded UI system, significantly reducing boot time.

---

## 🧠 What I Bring to Your Project

| Domain | Expertise |
|---|---|
| **UAV & Control Systems** | SITL simulation, PID attitude control, dynamic motor mixing, flight dynamics. |
| **Full-Stack Robotics** | Bridging advanced ROS 2/Gazebo kinematics with real-world embedded deployment. |
| **Embedded Firmware** | ESP32, RPi5, RTOS, embedded C/C++, custom ESC design, and high-frequency actuation. |
| **Sensor Fusion** | 2D LiDAR point clouds, IMU telemetry, and closed-loop data processing. |
| **AI-Augmented Dev** | Faster development cycles, smarter debugging, and rapid prototyping. |

---

## 📊 GitHub Stats

<div align="center">

![Ashwin's GitHub Stats](https://github-readme-stats.vercel.app/api?username=ashwinr-robotics&show_icons=true&theme=tokyonight&hide_border=true&bg_color=0d1117&title_color=a78bfa&icon_color=a78bfa&text_color=ffffff)

![Top Languages](https://github-readme-stats.vercel.app/api/top-langs/?username=ashwinr-robotics&layout=compact&theme=tokyonight&hide_border=true&bg_color=0d1117&title_color=a78bfa&text_color=ffffff)

</div>

---

## 📬 Let's Work Together

I am actively open to **internships, freelance robotics projects, and embedded systems roles** — whether it involves ROS 2 architecture, UAV firmware debugging, sensor integration, or building full prototypes from scratch.

<div align="center">

[![Email](https://img.shields.io/badge/Email-ashwinr.offhandles%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:ashwinr.offhandles@gmail.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Ashwin%20Ramesh-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ashwin-ramesh-b51647271)

</div>

<br/>

![Footer](https://capsule-render.vercel.app/api?type=waving&color=0:0f0c29,50:302b63,100:24243e&height=100&section=footer)

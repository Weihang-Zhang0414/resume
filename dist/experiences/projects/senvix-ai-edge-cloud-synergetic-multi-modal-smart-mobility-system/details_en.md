# SenviX All-Domain Smart Navigation: Intelligent Autonomous Navigation Cane for the Visually Impaired
**Project Lead** | January 2025 - March 2026

**TL;DR:** Led a team to develop a hardware-software integrated smart physical cane. By leveraging SLAM mapping and YOLO visual recognition technologies, the project achieved low-latency environmental perception and dynamic obstacle avoidance for the visually impaired via edge computing on a Raspberry Pi.

## 🎯 Objective
To address the safety pain points faced by the visually impaired in complex road conditions by building a smart assistive hardware device from 0 to 1. The device is designed to recognize high-frequency obstacles ahead in real-time, construct local 3D maps, and dynamically plan safe paths.

## 💻 Tech Stack
Python, YOLO Object Detection Algorithm, SLAM Real-time Mapping & Localization, Raspberry Pi, Multi-sensor Data Fusion

## 🛠️ Core Contributions
* **System Architecture & Development Coordination:** Designed a complete hardware closed-loop system encompassing "sensor acquisition - edge processing - tactile/voice feedback," and managed the overall software and hardware development schedule.
* **Vision Pipeline Upgrade & Benchmark:** Replaced an HSV-based traffic-light recognition method with YOLOv8 object detection and evaluated on 400+ urban scenes from the S2TLD dataset, increasing recall from 17.5% to 67.5% and F1 score from 27% to 70% on the same evaluation set.
* **Spatial Perception & Navigation Planning:** Utilized SLAM technology to fuse multi-sensor data for local map construction, providing high-precision spatial coordinate support for dynamic path planning and obstacle avoidance strategies.

## 🏆 Results & Impact
* Successfully built and deployed a physical prototype capable of independent and stable operation; won Third Prize in the 2025 Beijing "Challenge Cup" Capital College Students' Extracurricular Academic Science and Technology Works Competition and evaluated as a Municipal Level Project.

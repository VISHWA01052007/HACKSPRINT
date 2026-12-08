# HACKSPRINT – Autonomous Mobile Robot (AMR)

An autonomous mobile robot designed for intelligent indoor navigation, real-time mapping, localization, and obstacle avoidance using ROS 2 and integrated hardware.

## Project Overview

This project focuses on developing a hardware-integrated Autonomous Mobile Robot (AMR) capable of navigating indoor environments with minimal human intervention.

The robot combines LiDAR, IMU, wheel encoders, and a differential-drive mechanism to perceive its surroundings, estimate its position, build maps, and navigate toward specified destinations.

The system uses a distributed architecture with Raspberry Pi and Arduino Mega for high-level robotics processing and low-level hardware control.

## Hardware Components

| Component | Purpose |
|---|---|
| Raspberry Pi 4 | Main processing unit |
| Arduino Mega | Motor and hardware interfacing |
| RPLIDAR A2 M8 | 2D environmental scanning |
| IMU | Orientation and motion measurements |
| Wheel Encoders | Wheel movement feedback |
| Motor Driver | Motor speed and direction control |
| DC Geared Motors | Differential-drive locomotion |
| Battery System | Power supply |

## Software & Technologies

- **Operating System:** Ubuntu 22.04
- **Robotics Middleware:** ROS 2 Humble
- **Programming Languages:** Python, C++
- **Navigation:** ROS 2 Nav2
- **Mapping:** SLAM Toolbox
- **Robot Description:** URDF
- **Visualization:** RViz2
- **Communication:** Serial Communication
- **Version Control:** Git & GitHub

## Key Features

- Differential-drive mobile robot architecture.
- LiDAR-based environmental perception.
- Real-time 2D mapping using SLAM.
- Robot localization and odometry.
- IMU and wheel encoder feedback.
- Autonomous navigation using ROS 2 Nav2.
- Obstacle detection and avoidance.
- Hardware-software integration.

## System Architecture

The robot follows a distributed control architecture:

1. **Raspberry Pi:** Runs ROS 2 nodes and handles high-level robotics operations.
2. **Arduino Mega:** Interfaces with motor drivers and hardware components.
3. **LiDAR:** Provides environmental scan data.
4. **IMU and Encoders:** Provide motion and orientation feedback.
5. **ROS 2 Navigation Stack:** Handles mapping, localization, path planning, and navigation.

## ROS 2 Packages

The project is organized around ROS 2 packages for:

- Robot description and URDF.
- Hardware and motor control interfaces.
- LiDAR sensor integration.
- IMU and odometry processing.
- SLAM and mapping configurations.
- Nav2 navigation configurations.
- Robot visualization and launch files.

## Project Goals

- Develop a reliable indoor autonomous mobile robot.
- Achieve accurate mapping and localization.
- Implement autonomous navigation in indoor environments.
- Improve obstacle avoidance and navigation reliability.
- Build a scalable platform for industrial material handling applications.

## Future Improvements

- Multi-robot coordination and fleet management.
- AI-based task scheduling and optimization.
- Advanced object detection and recognition.
- Intelligent material handling.
- Edge AI integration.

## Project Status

**Development in Progress**

This project is continuously evolving through hardware integration, software development, testing, and performance improvements.

## Contributors

Developed as a robotics engineering project focused on Autonomous Mobile Robots and intelligent navigation.

---

**Technologies:** ROS 2 | Ubuntu | Python | C++ | Raspberry Pi | Arduino | LiDAR | SLAM | Nav2

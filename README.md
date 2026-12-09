# HACKSPRINT - Smart Mobile Robot for Autonomous Navigation and Object Handling

## Problem Statement

In industrial environments such as warehouses, manufacturing units, and factories, transporting materials between different locations often requires manual effort or predefined automated systems. These methods can increase human workload, consume time, and lack flexibility when obstacles or changes occur in the environment. There is a need for an intelligent mobile robotic system that can autonomously navigate indoor environments, identify obstacles, and support efficient material transportation.

## Description

HACKSPRINT is a hardware-integrated Autonomous Mobile Robot (AMR) developed for intelligent indoor navigation and material handling applications. The robot uses a differential-drive mechanism controlled through an Arduino Mega, while a Raspberry Pi 4 handles high-level processing using ROS 2.

An RPLIDAR sensor provides environmental scan data for mapping and obstacle detection. IMU and wheel encoder feedback support robot motion estimation and localization. ROS 2 SLAM Toolbox is used to generate 2D maps of the environment, while Nav2 enables autonomous navigation and path planning. The system is designed to provide a flexible platform for autonomous material transportation in industrial and warehouse environments.

## Key Features

- Differential-drive mobile robot with integrated motor control.
- LiDAR-based environmental scanning and obstacle detection.
- Real-time 2D mapping using ROS 2 SLAM Toolbox.
- Robot localization using sensor and odometry feedback.
- Autonomous path planning and navigation using ROS 2 Nav2.
- IMU and wheel encoder integration for motion estimation.
- Raspberry Pi and Arduino-based distributed hardware architecture.
- Designed for indoor industrial and warehouse material transportation applications.

## Technologies Used

- **Operating System:** Ubuntu 22.04
- **Robotics Middleware:** ROS 2 Humble
- **Programming Languages:** Python, C++
- **Mapping:** SLAM Toolbox
- **Navigation:** ROS 2 Nav2
- **Robot Modeling:** URDF
- **Visualization:** RViz2
- **Hardware Communication:** Serial Communication
- **Robot Platform:** Differential Drive

## Tools Used

- Visual Studio Code
- Git and GitHub
- RViz2
- ROS 2 Command Line Tools
- Arduino IDE
- SolidWorks (Mechanical Design)
- Linux Terminal

## Team Members

| Name | User ID | Year | Role |
|---|---|---|---|
| VISHWA G S | 7376241MZ158 | III | Team Leader |
| DHARRENYA S A | 7376241MZ110 | III | Team Member |
| BARANEDHARAN K | 7376241MZ106 | III | Team Member |
| SETHUPATHI A S | 7376241MZ146 | III | Team Member |
| R K SIDHARTH | 7376241MZ136 | III | Team Member |

## How to Run

### Prerequisites

- Ubuntu 22.04
- ROS 2 Humble
- ROS 2 development tools
- Required hardware drivers and dependencies

### 1. Clone the Repository

```bash
git clone https://github.com/VISHWA01052007/HACKSPRINT.git
```

### 2. Navigate to the Project Directory

```bash
cd HACKSPRINT
```

### 3. Install Dependencies

```bash
sudo apt update
sudo apt install ros-humble-desktop
sudo apt install python3-colcon-common-extensions
```

Install additional package dependencies according to the ROS 2 packages used in the project.

### 4. Build the ROS 2 Workspace

```bash
colcon build
```

### 5. Source the Workspace

```bash
source install/setup.bash
```

### 6. Launch the Robot

Launch commands for hardware initialization, SLAM, and autonomous navigation will be added based on the final project configuration.

**Note:** The project is under active development. Setup and execution instructions will be updated as hardware integration and software development progress.

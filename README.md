# Autonomous Mobile Robot Simulation (ROS 2 & Nav2)
<p align="center">
  <img src="Screenshot 2026-12-13 082237.png" alt="Robot Simulation" width="80%">
</p>



An autonomous differential-drive mobile robot simulation developed using **ROS 2 Jazzy** and **Gazebo Harmonic**. The project includes 3D robot modeling, sensor integration, SLAM mapping, and autonomous navigation.

---

## 🚀 Key Features
- **Robot Modeling & Simulation:** 3D model designed in Blender, exported as STL meshes, and defined using URDF/Xacro for simulation in Gazebo.
- **Custom Environment:** Custom Gazebo world environment defined via SDF with bridge communication using `ros_gz_bridge`.
- **SLAM Mapping:** 2D environmental occupancy grid mapping powered by **SLAM Toolbox**.
- **Autonomous Navigation:** Path planning, obstacle avoidance, and goal navigation integrated via **Nav2** and **AMCL** localization.

---

## 🛠️ Tech Stack & Tools
- **Framework:** ROS 2 (Jazzy)
- **Simulator:** Gazebo (Harmonic)
- **Navigation:** Nav2 Stack & AMCL
- **Mapping:** SLAM Toolbox
- **Design & Formats:** Blender, URDF/Xacro, SDF, STL Meshes, YAML
- **Languages / Build:** C++, Python, CMake (`ament_cmake`)

---

## 📂 Package Structure
```text
robot_description/
├── CMakeLists.txt
├── package.xml
├── config/             # Nav2 and SLAM parameters (YAML)
├── launch/             # ROS 2 launch files
├── maps/               # Generated 2D maps
├── meshes/             # 3D STL models (chassis, wheels, sensors)
├── worlds/             # Custom Gazebo SDF world
└── urdf/               # Robot description and sensor macros
⚙️ Build & Launch
Prerequisites
Ubuntu 24.04 / 22.04
ROS 2 Jazzy
Gazebo Harmonic
Nav2 & SLAM Toolbox packages
Installation
# Clone the repository
cd ~/ros2_ws/src
git clone https://github.com/youssefadel7104/autonomous-mobile-robot-ros2-nav2.git

# Build package
cd ~/ros2_ws
colcon build --packages-select robot_description
source install/setup.bash

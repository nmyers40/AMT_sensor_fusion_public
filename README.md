# Advanced Sensor Concepts for Robotics in Mining
## Author: Nathaniel Myers, Iowa State University
## Supervisor: Adam Pekarski, RWTH Aachen University
### The sensor fusion of a Livox Lidar sensor and a FLIR ADK thermal camera for autonomous mining safety
#### Abstract
In this project, the goal is to increase the information density and mitigate
misleading data in autonomous navigation for robotic mining systems. In a mining
environment, obscurants can reduce the quality of lidar data due to the high-
frequency laser beams the lidar uses. This project proposes implementing a thermal
camera to mitigate this pitfall, due to the longer wavelength of infrared radiation that the thermal camera measures. Additionally, implementing a thermal camera into an
autonomous navigation system would increase information density, providing data
that is useful to other aspects of navigation. Through the fusion of thermal camera
and lidar sensor data, the proposed system aims to localize people in the thermal
image frame or determine the validity of the lidar measurements.

*See* [Project Report](Nathaniel_UROP_Report.pdf) *for full report*

## Quick Start

First navigate to the project root. If the project is in the home directory, run the following prompt:
```bash
cd ~/sensor_fusion_ros2_ws
```
Next, build and source the project:
```bash
colcon build --symlink-install
source install/setup.bash
```

To run this project, ensure Ros2 Humble is installed and sourced. For more information regarding this, please reference [ROS 2 Documentation](https://docs.ros.org/). Once this is complete, build the project by running `colcon build` at the project root. The project should be rebuilt whenever changes are made to the source code.

Next, source the build by running `source install/setup.bash`. This must be run in any new terminal to run project code. This should also be run when new entry points are added. However, it is not necessary to source the build every time source code is changed. This is described in furthrt detail in the ROS 2 documentation.

To launch the project code, run ros2 `launch sensor_fusion sensor_fusion.launch.py`. This will launch the sensor nodes, the processing nodes, as well as an rviz configuration to visualize the system.

Launch the project and visualization:
```bash
launch sensor_fusion sensor_fusion.launch.py
```
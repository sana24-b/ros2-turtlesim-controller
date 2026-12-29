# ROS 2 Turtlesim Controller

A beginner-friendly ROS 2 Python package that controls the Turtlesim robot by publishing velocity commands to `/turtle1/cmd_vel`.

## Features
- Python ROS 2 node using `rclpy`
- Publishes `geometry_msgs/Twist` messages
- Demonstrates automatic circular motion
- Uses a standard ROS 2 Python package structure

## Tech Stack
- ROS 2 Jazzy
- Python
- `rclpy`
- `geometry_msgs`
- Turtlesim

## Prerequisites
- ROS 2 Jazzy installed and sourced
- Turtlesim package installed

## Build and Run
Create or use a ROS 2 workspace, then place this package in its `src` directory.

```bash
cd ~/ros2_ws
colcon build --packages-select turtle_controller
source install/setup.bash
```

In a new terminal, launch Turtlesim:

```bash
source /opt/ros/jazzy/setup.bash
ros2 run turtlesim turtlesim_node
```

In another terminal, run the controller:

```bash
source /opt/ros/jazzy/setup.bash
source ~/ros2_ws/install/setup.bash
ros2 run turtle_controller turtle_controller
```

## Concepts Practiced
- ROS 2 workspaces and packages
- Nodes and publishers
- Topics and message types
- Velocity control with `Twist`
- Building packages with `colcon`

---
**Author:** [sana24-b](https://github.com/sana24-b)
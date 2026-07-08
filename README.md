# ROS2 Turtlesim Controller

## Overview
A simple ROS2 Python project that controls the turtlesim robot by publishing `Twist` messages to `/turtle1/cmd_vel`.

## Features
- ROS2 Python Node
- Publisher
- Twist Message
- Automatic Circular Motion
- Built using rclpy

## Technologies
- ROS2 Jazzy
- Python
- rclpy
- geometry_msgs

## How to Run

Launch turtlesim:

```bash
ros2 run turtlesim turtlesim_node
```

Run the controller:

```bash
ros2 run turtle_controller turtle_controller
```

## Learning Outcomes

- ROS2 Workspace
- ROS2 Packages
- ROS2 Nodes
- Publishers
- Topics
- Twist Messages
- colcon build
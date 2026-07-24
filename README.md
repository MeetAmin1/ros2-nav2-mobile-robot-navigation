# ROS 2 Nav2 Mobile Robot Navigation

A ROS 2 and Gazebo Classic simulation of a differential-drive mobile robot with LiDAR and IMU sensing, AMCL localization, and goal-directed navigation using the Nav2 stack.

> This project integrates a manually configured Nav2 navigation pipeline with the supplied Testbed-T1.0.0 robot simulation. The primary contribution is the navigation stack: map loading, localization, planning, control, costmaps, lifecycle management, behavior-tree execution, and launch orchestration.

## Features

- Differential-drive mobile robot model defined using URDF/Xacro
- Custom STL meshes and Gazebo simulation environment
- Simulated 360-degree LiDAR, IMU, wheel odometry, and TF publication
- Prebuilt occupancy-grid map for localization and navigation
- AMCL particle-filter localization
- NavFn global path planner
- DWB local trajectory controller
- Local and global costmaps with obstacle and inflation layers
- Behavior-tree-based `NavigateToPose` execution
- Modular launch files for simulation, localization, and navigation
- Combined launch file for starting the complete system
- RViz visualization and ROS 2 debugging commands

## Navigation Architecture

```text
                              +----------------------+
                              |  RViz / Action Goal  |
                              +----------+-----------+
                                         |
                                         v
+------------+     +--------+     +---------------+     +----------------+
| Map Server | --> |  AMCL  | --> | BT Navigator  | --> | Planner Server |
+------------+     +--------+     +---------------+     |    (NavFn)     |
                      ^                                    +-------+--------+
                      |                                            |
                /scan, /odom                                       v
                      |                                    +----------------+
+---------------------+------------------+                 | Controller     |
| Gazebo Differential-Drive Robot        | <--- /cmd_vel --| Server (DWB)   |
| LiDAR + IMU + Odometry + TF            |                 +----------------+
+----------------------------------------+
```

## Repository Structure

```text
.
├── testbed_bringup/
│   ├── launch/                 # Complete simulation bringup
│   └── maps/                   # Occupancy map and metadata
│
├── testbed_description/
│   ├── launch/                 # Robot-state and RViz launch files
│   ├── meshes/                 # Robot STL meshes
│   ├── rviz/                   # RViz configurations
│   └── urdf/                   # Xacro, Gazebo plugins, and transmissions
│
├── testbed_gazebo/
│   ├── launch/                 # Gazebo world and robot spawning
│   ├── models/                 # Custom simulation models
│   └── worlds/                 # Empty and playground worlds
│
└── testbed_navigation/
    ├── behavior_trees/         # Navigation behavior tree
    ├── config/                 # AMCL, map-server, and Nav2 parameters
    └── launch/                 # Modular and combined navigation launch files
```

## Core Navigation Configuration

| Component | Configuration |
|---|---|
| Localization | AMCL with differential-motion model |
| Global planner | NavFn planner |
| Local controller | DWB local planner |
| Global frame | `map` |
| Odometry frame | `odom` |
| Robot frame | `base_footprint` |
| Laser topic | `/scan` |
| Odometry topic | `/odom` |
| Velocity command | `/cmd_vel` |
| Map resolution | `0.05 m/pixel` |
| Robot radius | `0.22 m` |
| Maximum linear velocity | `0.26 m/s` |
| Maximum angular velocity | `1.0 rad/s` |

## Requirements

The project expects a ROS 2 environment with Gazebo Classic support.

Required packages include:

- ROS 2
- Gazebo Classic and `gazebo_ros_pkgs`
- Navigation2
- Xacro
- Robot State Publisher
- Joint State Publisher
- RViz 2
- Colcon
- rosdep

Install the main ROS dependencies using:

```bash
sudo apt update
sudo apt install \
  ros-${ROS_DISTRO}-gazebo-ros-pkgs \
  ros-${ROS_DISTRO}-navigation2 \
  ros-${ROS_DISTRO}-nav2-bringup \
  ros-${ROS_DISTRO}-nav2-rviz-plugins \
  ros-${ROS_DISTRO}-xacro \
  ros-${ROS_DISTRO}-robot-state-publisher \
  ros-${ROS_DISTRO}-joint-state-publisher \
  ros-${ROS_DISTRO}-rviz2
```

## Build Instructions

Create a ROS 2 workspace and clone the repository inside its `src` directory:

```bash
source /opt/ros/${ROS_DISTRO}/setup.bash

mkdir -p ~/ros2_ws/src
cd ~/ros2_ws/src

git clone https://github.com/MeetAmin1/ros2-nav2-mobile-robot-navigation.git

cd ~/ros2_ws
rosdep install --from-paths src --ignore-src -r -y
colcon build --symlink-install
source install/setup.bash
```

Add the workspace to your shell startup file if required:

```bash
echo "source ~/ros2_ws/install/setup.bash" >> ~/.bashrc
source ~/.bashrc
```

## Running the Complete System

Start Gazebo, spawn the robot, open RViz, load the map, initialize AMCL, and start the Nav2 servers with one command:

```bash
ros2 launch testbed_navigation testbed_nav_system.launch.py
```

The robot is spawned at approximately:

```text
x = 0.0 m
y = 5.0 m
yaw = 0.0 rad
```

AMCL uses the same pose as its configured initial estimate.

## Running the System in Separate Terminals

### Terminal 1 — Simulation and RViz

```bash
source ~/ros2_ws/install/setup.bash
ros2 launch testbed_bringup testbed_full_bringup.launch.py
```

### Terminal 2 — Localization and Navigation

```bash
source ~/ros2_ws/install/setup.bash
ros2 launch testbed_navigation full_navigation.launch.py
```

## Sending a Navigation Goal

Before sending a goal, confirm that the navigation action server is available:

```bash
ros2 action list | grep navigate
```

Expected actions include:

```text
/navigate_to_pose
/navigate_through_poses
```

Send a goal from the terminal:

```bash
ros2 action send_goal --feedback \
  /navigate_to_pose \
  nav2_msgs/action/NavigateToPose \
  "{pose: {header: {frame_id: map}, pose: {position: {x: 2.0, y: 2.0, z: 0.0}, orientation: {x: 0.0, y: 0.0, z: 0.0, w: 1.0}}}}"
```

Choose goal coordinates that lie in free space on the occupancy map.

For RViz-based navigation:

1. Set the RViz fixed frame to `map`.
2. Add the Nav2 panel or Nav2 Goal tool if it is not already visible.
3. Select a reachable pose on the map.
4. Observe the generated global path, local trajectory, velocity commands, and robot motion in Gazebo.

## Useful Debug Commands

Check the LiDAR update rate:

```bash
ros2 topic hz /scan
```

Inspect one odometry message:

```bash
ros2 topic echo /odom --once
```

Check the transform chain:

```bash
ros2 run tf2_ros tf2_echo map base_footprint
```

Monitor velocity commands:

```bash
ros2 topic echo /cmd_vel
```

Inspect active lifecycle nodes:

```bash
ros2 lifecycle nodes
```

Inspect the navigation action state:

```bash
ros2 action info /navigate_to_pose
```

## Launch Files

| Launch file | Purpose |
|---|---|
| `testbed_bringup/testbed_full_bringup.launch.py` | Starts the robot description, Gazebo environment, robot spawning, and RViz |
| `testbed_navigation/map_loader.launch.py` | Starts the map server only |
| `testbed_navigation/localization.launch.py` | Starts the map server and AMCL |
| `testbed_navigation/navigation.launch.py` | Starts planner, controller, behavior, and BT navigator servers |
| `testbed_navigation/full_navigation.launch.py` | Starts localization and navigation |
| `testbed_navigation/testbed_nav_system.launch.py` | Starts the complete simulation and navigation system |

## Current Scope

This repository demonstrates point-to-point navigation on a prebuilt map. It does not currently provide:

- Online SLAM or autonomous map generation
- Autonomous exploration
- Multi-robot navigation
- Real-hardware drivers
- Dynamic replanning benchmarks or quantitative navigation evaluation
- A complete recovery-oriented behavior tree

## Potential Improvements

- Add SLAM Toolbox for online mapping
- Add a richer recovery behavior tree using clear-costmap, spin, backup, and wait actions
- Add Nav2 RViz displays to the default RViz configuration
- Add automated launch and navigation tests
- Record demonstration videos and ROS bag files
- Add navigation metrics such as success rate, path length, travel time, and minimum obstacle clearance
- Port the stack from Gazebo Classic to modern Gazebo
- Add real-robot hardware interfaces and sensor drivers

## Attribution

The robot description and Gazebo testbed originate from the supplied Testbed-T1.0.0 simulation assets. This repository extends that simulation with a custom ROS 2 Navigation2 integration and supporting configuration.

## Author

**Meet Amin**

- GitHub: [MeetAmin1](https://github.com/MeetAmin1)

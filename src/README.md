# Group12 Robotic Navigation Source Workspace

This `src` directory is the catkin source workspace for the robotic navigation
experiments. The latest experiment 3-5 code and the saved map are already kept
in this directory.

Repository: https://github.com/AnXMuy/RoboticNavigationXJTU26

## Build

Copy or place this `src` directory under a catkin workspace, then build:

```bash
cd ~/catkin_ws
catkin_make
source devel/setup.bash
```

The saved map used by localization and navigation is:

```text
src/ebot_bringup/maps/nav.pgm
src/ebot_bringup/maps/nav.yaml
```

Before running localization or navigation on a different real site, replace
these two map files with the map generated in experiment 3.

## Experiment 1

```bash
roslaunch plumbing_pub_sub pub_sub.launch
roslaunch plumbing_server_client server.launch
roslaunch plumbing_server_client client.launch num1:=10 num2:=20
```

## Experiment 2

```bash
roslaunch vehicle_sim vehicle_sim_rviz.launch
rosrun teleop_twist_keyboard teleop_twist_keyboard.py
```

## Experiment 3

Mapping builds the static occupancy grid used by experiments 4 and 5.

Simulation mapping:

```bash
roslaunch ebot_bringup bringup.launch simulation:=true
roslaunch ebot_bringup slam_gmapping.launch
rosrun teleop_twist_keyboard teleop_twist_keyboard.py
```

Real-robot mapping:

```bash
roslaunch ebot_bringup bringup.launch
roslaunch ebot_bringup slam_hector.launch
rosrun teleop_twist_keyboard teleop_twist_keyboard.py
cd src/ebot_bringup/maps
rosrun map_server map_saver -f nav
```

Useful RViz displays: `Map`, `LaserScan`, `TF`, and `RobotModel`.

## Experiment 4

Localization loads the saved map and runs RF2O + AMCL. Start the robot first,
then launch localization:

```bash
roslaunch ebot_bringup bringup.launch
roslaunch ebot_bringup test_amcl.launch
rviz
```

In RViz, add `Map`, `LaserScan`, `TF`, `RobotModel`, and `PoseArray`
(`/particlecloud`). Use `2D Pose Estimate` to initialize the pose, then move the
robot slowly until the particle cloud converges and the laser scan aligns with
the map.

## Experiment 5

Navigation reuses the experiment 4 localization chain, then starts `move_base`
with global and local costmaps:

```bash
roslaunch ebot_bringup bringup.launch
roslaunch ebot_bringup test_nav.launch
rviz
```

In RViz, add the global/local costmaps and global/local paths, then use
`2D Nav Goal` to publish a target. The target is sent to
`/move_base_simple/goal`; `move_base` plans a global path and the local planner
publishes `/cmd_vel`.

## Experiment 6

PID path tracking simulation:

```bash
roslaunch pid_controller simple_follow.launch
```

Switch to another reference path or tune PID gains:

```bash
roslaunch pid_controller simple_follow.launch \
  path_file:=$(rospack find pid_controller)/waypoints/heart.csv \
  kp:=0.85 ki:=0.02 kd:=0.18 target_speed:=0.45
```

The control experiment treats `cmd_vel.angular.z` as the equivalent front-wheel
steering angle in the Ackermann/bicycle model. The PID controller can also
subscribe to `/move_base/GlobalPlanner/plan` and use the global planner output as
its reference path.

Replace `ebot_bringup/maps/nav.yaml` and `nav.pgm` with the real map generated
in experiment 3 before running localization or navigation on the robot.

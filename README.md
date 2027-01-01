# ROS 2 + Gazebo Mobile Manipulator Simulation

ROS 2 | Gazebo | URDF / Xacro | Joint Effort Control

A differential-drive mobile robot with a 2-DOF arm (4 actuated joints) built from scratch in URDF/Xacro and simulated in Gazebo with `ros_gz_bridge`.

![Robot arm moving in Gazebo](docs/images/gazebo_demo.gif)

## 1. System Architecture

```mermaid
flowchart LR
    A[Teleop / Trajectory Node\n/cmd_vel & Joint Targets] --> B[ros_gz_bridge\nClock, TF, Joint States, Commands]
    B --> C[Gazebo Physics Engine\nDiffDrive & JointPositionController]
    C --> D[Custom URDF/Xacro Robot\n2-Wheel Base + 2-DOF Arm]
    C --> E[RViz2 Visualization\nTF Tree & Joint States]
```

## 2. Robot Design & Control Stack

* **Mobile Base (`coach_robot_description`):** Chassis with 2 actuated differential-drive wheels and a passive low-friction caster sphere.
* **Articulated Arm:** 3-link serial chain (`arm_base_link` -> `forearm_link` -> `hand_link`) with revolute joint limits, damping, and reusable inertia tensor macros in `common_properties.urdf.xacro`.
* **Actuation & Control:**
  * `DiffDrive`: Maps `/cmd_vel` twists to left and right wheel angular velocities.
  * `JointPositionController`: Closed-loop proportional effort control (`effort = Kp * error`) tuned independently per arm joint.
  * `ros_gz_bridge`: Bidirectional topic bridge syncing simulation clock, `/tf`, `/joint_states`, and actuator commands between Gazebo and ROS 2.

## 3. Verification

Every link origin, collision mesh, and joint axis was verified visually against RViz2's TF frames before enabling physics plugins:

![Robot in RViz](docs/images/rviz_robot.png)

## 4. Quickstart

```bash
# Build workspace
colcon build --packages-select coach_robot_description coach_robot_bringup
source install/setup.bash

# Launch Gazebo simulation + ROS 2 bridge
ros2 launch coach_robot_bringup my_robot_gazebo.launch.xml

# Launch standalone RViz2 URDF/TF inspection
ros2 launch coach_robot_description display.launch.py
```

## 5. Engineering Roadmap

* **Control Upgrade:** Replace proportional joint controllers with full PID and computed-torque / LQR trajectory tracking.
* **Kinematics:** Add a 2-link analytical Inverse Kinematics (IK) node to command end-effector `(x, z)` positions directly.
* **Autonomy:** Integrate 2D LiDAR and Nav2 for mobile manipulation inside obstacle-filled Gazebo worlds.

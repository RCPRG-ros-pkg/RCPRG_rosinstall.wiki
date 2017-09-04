# Installation
Please follow the steps described in section [Set up: Velma (latest version)](https://github.com/RCPRG-ros-pkg/RCPRG_rosinstall/wiki/Set-up:-Velma-(latest-version)).
The simulator is provided in both versions: `latest` and `latest_hw`, but if You don't want to run real hardware, install the simulation-only version.

# Running the simulator
The setup.bash script of the 'top' workspace must be sourced in each terminal:

    source [path_to_workspace]/top/devel/setup.bash

Run:
1. `roscore`
1. RE of simulated Velma robot:

    `roslaunch velma_sim_gazebo velma_gazebo_re.launch`

1. VE of simulated Velma robot:

    `roslaunch velma_core_ve_body velma_gazebo_ve_body.launch`

1. CS of core agent:

    `roslaunch velma_core_cs velma_core_cs.launch`

1. CS of task agent:

    `roslaunch velma_task_cs_ros_interface velma_task_cs_ros_interface.launch`

All four subsystems must run on one machine.

You can also run:
* rqt utility to see the state of the subsystems:

    `rosrun rqt_agent rqt_agent`

* rviz to see the state of the robot:

    `rosrun rviz rviz`

* gazebo client to see the state of simulator:

    `gzclient`

* planner for Velma robot (needed by some test scripts):

    `roslaunch planner planner.launch`

* example scripts:
  * for grippers:

    `rosrun velma_task_cs_ros_interface test_grippers.py`

    this is also a testing script.

  * for Cartesian impedance:

    `rosrun velma_task_cs_ros_interface test_cimp.py`

    this script requires running planner.

  * for joint impedance:

    `rosrun velma_task_cs_ros_interface test_jimp.py`

  * for head:

    `rosrun velma_task_cs_ros_interface test_head.py`
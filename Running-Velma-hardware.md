# Installation
Please follow the steps described in section [Set up: Velma (latest version)](https://github.com/RCPRG-ros-pkg/RCPRG_rosinstall/wiki/Set-up:-Velma-(latest-version)).
To run Velma hardware, the version `latest_hw` must be installed.

# Running the hardware
1. Turn on main power supply. It is located in P109 near the main door.

1. Turn on `lwr-controller` PC loctated in server room.

1. Turn on both KUKA hardware controllers and wait till they are fully initialized.

1. On both KCP (KUKA Control Panel):

    1. Click **Ackn. All**.

    1. From menu **Configure** choose **6 set tool/base**, set **tool no.** parameter to **2** and click **OK**.

    1. In the file browser select file **fri_start** and choose **Select**.

    1. Switch the **Mode Selector** key to position **Automatic** (upper-left).

    1. Click button **Enable drives** (the button next to the **Mode Selector** key).

    1. Run the script by pushing several times the **Start Key** button (the green button with **+** sign). All three indicators at the bottom of the screen should be green.

1. The following commands should be executed in multiple terminals. In each terminal, workspace configuration file should be sourced: `source path_to_workspace/top/devel/setup.bash` and ROS master URI should be set to lwr-controller: `export ROS_MASTER_URI=http://lwr-controller:11311`

1. Execute the following commands on **lwr-controller** using multiple SSH connections:

    1. `roscore`

    1. `roslaunch velma_ec_driver velma_ec_re.launch`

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
This page describes how to set up workspace for WUT Velma robot.

# Requirements
The workspace was tested for the following environment:
* Ubuntu 16.04 with ros-kinetic

All dependencies should be satisfied on machines in labs 012 and P109. In case of any errors please contact the maintainer.

Please note that ros-kinetic-desktop package should be installed.
Gazebo should be uninstalled.

Update:
Currently, there is a mistake in ros-kinetic-desktop package, so it depends on Gazebo.
The workaround is to install the following packages:
ros-kinetic-common-tutorials, ros-kinetic-geometry-tutorials, ros-kinetic-robot, ros-kinetic-ros-tutorials, ros-kinetic-roslint, ros-kinetic-visualization-tutorials, ros-kinetic-viz

The details on workspace dependencies are provided during the set-up procedure.

# Set-up
Source ROS Kinetic: `source /opt/ros/kinetic/setup.bash`.
Download the [set-up script](https://raw.githubusercontent.com/RCPRG-ros-pkg/RCPRG_rosinstall/master/velma_setup.sh). Change its permissions and execute: `chmod 755 velma_setup.sh && velma_setup.sh [version] directory`.
If version is omitted, the newest stable version is downloaded.
To see the full list of available versions execute the script without arguments.
The argument `directory` is the destination installation directory.

Wait till workspace is downloaded and compiled. It may take a while (few hours).

# Running the simulator
The workspace's setup.bash must be sourced in each terminal :`source [path_to_workspace]/top/devel/setup.bash`.
Run:
1. `roscore`
1. VE of simulated Velma robot: `roslaunch velma_sim_gazebo velma_gazebo_re_ve.launch`
1. CS of core agent: `roslaunch velma_core_cs velma_core_cs.launch`
1. CS of task agent: `roslaunch velma_task_cs_ros_interface velma_task_cs_ros_interface.launch`

All three subsystems must run on one machine.

You can also run:
* rqt utility to see the state of the subsystems: `rosrun rqt_agent rqt_agent`
* rviz to see the state of the robot: `rosrun rviz rviz`
* gazebo client to see the state of simulator: `gzclient`
* example scripts:
  * for Cartesian impedance: `rosrun velma_task_cs_ros_interface cimp_test.py`
  * for joint impedance: `rosrun velma_task_cs_ros_interface jimp_test.py`

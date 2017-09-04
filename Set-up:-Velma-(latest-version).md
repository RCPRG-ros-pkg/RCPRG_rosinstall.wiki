This page describes how to set up workspace for WUT Velma robot (simulation, latest version).

# Requirements
The workspace was tested for the following environment:
* Ubuntu 16.04 with ros-kinetic

You should uninstall some packages using command:

    sudo apt remove ros-kinetic-desktop-full libignition-math2 gazebo7\
      gazebo7-common gazebo7-plugin-base ros-kinetic-gazebo-msgs ros-kinetic-gazebo-ros-control\
      ros-kinetic-gazebo-ros


And to install dependencies, use command:

    sudo apt install python-wstool ruby-dev ros-kinetic-pcl-ros\
     libprotobuf-dev libprotoc-dev protobuf-compiler libtinyxml2-dev\
     libtar-dev libtbb-dev libfreeimage-dev libignition-transport0-dev omniorb omniidl\
     libomniorb4-dev libxerces-c-dev doxygen python-catkin-tools libqtwebkit-dev libgts-dev\
     ros-kinetic-polled-camera ros-kinetic-camera-info-manager\
     ros-kinetic-control-toolbox ros-kinetic-controller-manager-msgs\
     ros-kinetic-controller-manager ros-kinetic-urdfdom-py ros-kinetic-transmission-interface\
     ros-kinetic-eigen-conversions ros-kinetic-octomap ros-kinetic-octomap-ros\
     ros-kinetic-joint-limits-interface ros-kinetic-ompl ros-kinetic-controller-interface\
     ros-kinetic-moveit-planners-ompl ros-kinetic-moveit-planners\
     ros-kinetic-moveit-ros-planning-interface

All dependencies should be satisfied on machines in labs 012 and P109. In case of any errors please contact the maintainer.

Please note that ros-kinetic-desktop package should be installed.
Gazebo should be uninstalled.

Update:
Currently, there is a mistake in ros-kinetic-desktop package, so it depends on Gazebo.
The workaround is to install the following packages:

    sudo apt install ros-kinetic-common-tutorials ros-kinetic-geometry-tutorials\
     ros-kinetic-robot ros-kinetic-ros-tutorials ros-kinetic-roslint\
     ros-kinetic-visualization-tutorials ros-kinetic-viz

and uninstall ros-kinetic-desktop:

    sudo apt remove ros-kinetic-desktop

The details on workspace dependencies are provided during the set-up procedure.

Also, for hardware support, libuio must be installed on the machine of compilation.
Our branch of libuio is [here](https://github.com/RCPRG-ros-pkg/libuio).
For simulation only, libuio is not needed.

# Set-up

## Common part

Source ROS Kinetic: 

    source /opt/ros/kinetic/setup.bash

Download the [set-up script](https://raw.githubusercontent.com/RCPRG-ros-pkg/RCPRG_rosinstall/master/velma_setup.sh). Change its permissions:

    chmod 755 velma_setup.sh 

and execute (it may take few hours):

    ./velma_setup.sh <version> directory

To see the full list of available versions execute the script without arguments.
The argument `directory` is the destination installation directory.

## Simulation only
In this case, <version> should be set to 'latest'.

## Simulation and hardware support
In this case, <version> should be set to 'latest_hw'.
Please note, that [libuio](https://github.com/RCPRG-ros-pkg/libuio) must be installed for hardware support.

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

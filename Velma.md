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
Download the [set-up script](https://raw.githubusercontent.com/RCPRG-ros-pkg/RCPRG_rosinstall/master/velma_setup.sh).
Change its permissions and execute: `velma_setup.sh [version] directory`.
If version is omitted, the newest stable version is downloaded.
To see the full list of available versions execute the script without arguments.
The argument `directory` is the destination installation directory.


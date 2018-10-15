**WARNING:** This page is outdated!

This page describes how to set up workspace for WUT Velma robot simulation.

# Requirements
The workspace was tested for the following environment:
* Ubuntu 16.04 with ros-kinetic

The details on workspace dependencies are provided during the set-up procedure.
All dependencies should be satisfied on machines in labs 012 and P109. In case of any errors please contact the maintainer.

# Building from sources

Source ROS Kinetic: 

    source /opt/ros/kinetic/setup.bash

Download the [set-up script](https://raw.githubusercontent.com/RCPRG-ros-pkg/RCPRG_rosinstall/master/setup_stero.sh). Change its permissions:

    chmod 755 setup_stero.sh 

and execute (it may take few hours):

    ./setup_stero.sh build_directory build_type

If your do not have enough RAM (8GB), you should set number of threads to lower value (e.g. 2), using `-j` option.
The argument `build_directory` is the destination directory and `build_type` can be one of the following: *Debug*, *DebWithRelInfo*, *Release*. Build type should be set to *DebWithRelInfo*, unless there is not enough space on your partition (about 20GB). For much smaller size of build objects, use *Release* build type.

# Documentation for WUT Velma System

Documentation for WUT Velma system is available [here](https://rcprg-ros-pkg.github.io/velma_docs).

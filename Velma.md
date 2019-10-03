# Setup of Velma robot controller

This page describes how to set up workspace for WUT Velma robot simulation.
The build procedure was tested in *Ubuntu 18.04* with *ROS melodic*.
The details on workspace dependencies are provided during the set-up procedure.
All dependencies should be satisfied on machines in labs 012 and P109. In case of any errors please contact the maintainer.
Also, the workspaces are installed on all machines in P109 in */opt* directory.

## Building from sources

Clone branch melodic-devel of this repo:

    git clone -b melodic-setup-working https://github.com/RCPRG-ros-pkg/RCPRG_rosinstall.git

Change current working directory to the downloaded folder:

    cd RCPRG_rosinstall

Source ROS melodic: 

    source /opt/ros/melodic/setup.bash

Now you can run the setup script. The script has several arguments.
For Gazebo simulation run the following command:

    ./setup.sh -d ~\velma -b Release -g -o -f -v

The command will install 4 workspaces: for *Gazebo*, *Orocos*, *FABRIC* and *Velma* in directory *velma* in your home folder.
The whole setup procedure may take several hours.
Type

    ./setup.sh --help

for documentation of all arguments.

## Documentation for WUT Velma System

Documentation for WUT Velma system is available [here](https://rcprg-ros-pkg.github.io/velma_docs).

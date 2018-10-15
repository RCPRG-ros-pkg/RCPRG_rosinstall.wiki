# Setup of Velma robot controller

This page describes how to set up workspace for WUT Velma robot simulation.
The build procedure was tested in *Ubuntu 18.04* with *ROS melodic*.
The details on workspace dependencies are provided during the set-up procedure.
All dependencies should be satisfied on machines in labs 012 and P109. In case of any errors please contact the maintainer.
Also, the workspaces are installed on all machines in P109 in */opt* directory.

## Building from sources

Clone branch melodic-devel of this repo:

    git clone -b melodic-devel https://github.com/RCPRG-ros-pkg/RCPRG_rosinstall.git

Change current working directory to the downloaded folder:

    cd RCPRG_rosinstall

Source ROS melodic: 

    source /opt/ros/melodic/setup.bash

Run *setup.sh* script. It has the following arguments:

    ./setup.sh build_directory build_type [options]

where:
 * **build_directory** is a directory where all workspaces will be downloaded and build.
 * **build_type** can be one of (*Debug* | *RelWithDebInfo* | *Release*). Default and recommended option is *RelWithDebInfo*, i.e. release build with some debug symbols. Build type should be set to *DebWithRelInfo*, unless there is not enough space on your partition (about 20GB). For much smaller size of build objects, use *Release* build type.
 * Options:
   * **-i [ --install ] arg**   Install to directory *arg*
   * **-j arg**                 Use *arg* CPU cores. By default, all cores are used. You should limit number of cores according to available RAM. Compilation uses about 2GB of RAM per core, e.g. if you have 8GB RAM, you should use opition -j 3.

Example setup command:

    ./setup.sh ~/ws RelWithDebInfo -j 3

This command will create *ws* directory in your home directory and download and build all catkin workspaces needed for running simulated Velma system.
The whole setup procedure may take several hours.

## Documentation for WUT Velma System

Documentation for WUT Velma system is available [here](https://rcprg-ros-pkg.github.io/velma_docs).

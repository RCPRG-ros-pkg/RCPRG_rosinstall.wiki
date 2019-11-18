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

### Option 1: If you need full installation of all workspaces (ws_gazebo, ws_orocos, ws_fabric and ws_velma_os), then:
Source ROS melodic: 

    source /opt/ros/melodic/setup.bash

Now you can run the setup script. The script has several arguments.
To build all required workspaces run the following command:

    ./setup.sh -x /opt/ros/melodic -d ~/velma -b Release -g -o -f -v

The command will install 4 workspaces: for *Gazebo*, *Orocos*, *FABRIC* and *Velma* in directory *velma* in your home folder.
The whole setup procedure may take several hours.

### Option 2: If you have already insalled ws_gazebo workspace then:
Source ws_gazebo workspace: 

    source /opt/ws_gazebo/setup.bash

Now you can run the setup script. The script has several arguments.
To build all required workspaces run the following command:

    ./setup.sh -x /opt/ws_gazebo -d ~/velma -b Release -o -f -v

The command will install 3 workspaces: for *Orocos*, *FABRIC* and *Velma* in directory *velma* in your home folder.
The whole setup procedure may take several hours.

### Issues

Type

    ./setup.sh --help

for documentation of all arguments.

If the build procedure consumes all your RAM, then you should limit the number of CPUs using e.g. parameter: -- -j 2

    ./setup.sh -x /opt/ros/melodic -d ~/velma -b Release -g -o -f -v -- -j 2

or

    ./setup.sh -x /opt/ws_gazebo -d ~/velma -b Release -o -f -v -- -j 2

if you are installing over /opt/ws_gazebo
## Documentation for WUT Velma System

Documentation for WUT Velma system is available [here](https://rcprg-ros-pkg.github.io/velma_docs).

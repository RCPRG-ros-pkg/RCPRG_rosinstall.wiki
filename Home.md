Welcome to the RCPRG_rosinstall wiki!
# BarrettHand simulation:
## You should install:
1. Ubuntu 14.04 LTS
2. ROS Indigo:

    `sudo apt-get install ros-indigo-desktop-full`
3. DART (http://dartsim.github.io)

    `sudo apt-get install libdart5-dev`

    `sudo apt-get install libdart-core5-dev`
4. Eigen:

    `sudo apt-get install libeigen3-dev`
5. PCL:

    `sudo apt-get install ros-indigo-pcl-ros`

    `sudo apt-get install ros-indigo-pcl-conversions`

## Compilation:
    `cd ~`
    `wget https://raw.githubusercontent.com/RCPRG-ros-pkg/RCPRG_rosinstall/master/barretthand_sim_setup.sh -O barretthand_sim_setup.sh`
    `chmod 755 barretthand_sim_setup.sh`
    `./barretthand_sim_setup.sh ws_barretthand_sim`

## Running:
### In the first terminal:
    `cd ~/ws_barretthand_sim/underlay`
    `source devel/setup.bash`
    `roscore`
### In the second terminal:
    `cd ~/ws_barretthand_sim/underlay`
    `source devel/setup.bash`
    `roslaunch barrett_hand_defs upload_robot.launch`
### In the third terminal:
    `cd ~/ws_barretthand_sim/underlay`
    `source devel/setup.bash`
    `rosrun rviz rviz`
    (add the robot_model and markers' topic)
### In the fourth terminal:
    `cd ~/ws_barretthand_sim/underlay`
    `source devel/setup.bash`
    `rosrun barrett_hand_sim_dart gen_models.sh`
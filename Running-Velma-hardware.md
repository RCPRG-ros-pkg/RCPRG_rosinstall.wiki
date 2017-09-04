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

1. The following commands should be executed in multiple terminals. In each terminal, workspace configuration file should be sourced:

    `source path_to_workspace/top/devel/setup.bash`

    and ROS master URI should be set to lwr-controller: 

    `export ROS_MASTER_URI=http://lwr-controller:11311`

1. Execute the following commands on **lwr-controller** using multiple SSH connections:

    1. Initialize ROS:

        `roscore`

    1. Run real effector of torso, neck and grippers (devices connected to Ethercat):

        `roslaunch velma_ec_driver velma_ec_re.launch`

    1. Run real effector of right manipulator:

        `roslaunch velma_core_re_lwr velma_re_lwr_r.launch`

    1. Run real effector of left manipulator:

        `roslaunch velma_core_re_lwr velma_re_lwr_l.launch`

    1. Run virtual effector of whole body:

        `roslaunch velma_core_ve_body velma_gazebo_ve_body.launch cset:=true`

        the **cset** roslaunch argument indicates that the subsystem should run on single, predefined cpu.

    1. Run control subsystem of the core agent:

        `roslaunch velma_core_cs velma_core_cs.launch cset:=true`

        the **cset** roslaunch argument indicates that the subsystem should run on single, predefined cpu.

    1. Run ROS interface of the control subsystem of the task agent:

        `roslaunch velma_task_cs_ros_interface velma_task_cs_ros_interface.launch`

1. You can also run some visualization tools on remote machine (other than **lwr-controller**):
    * rqt utility to see the state of the subsystems:

        `rosrun rqt_agent rqt_agent`

    * rviz to see the state of the robot:

        `rosrun rviz rviz`

1. In order to realize some simple tasks, planner must be running on remote machine:

    `roslaunch planner planner.launch`

It is recommended to run high-level control programs on **lwr-controller** to aviod time synchronization issues between lwr-controller and other PCs.

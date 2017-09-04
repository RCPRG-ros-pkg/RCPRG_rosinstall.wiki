Currently, tests are implemented as python scripts that move the robot around and check results:
  * for grippers:

    `rosrun velma_task_cs_ros_interface test_grippers.py`

  * for Cartesian impedance:

    `rosrun velma_task_cs_ros_interface test_cimp.py`

    this script requires running planner.

  * for joint impedance:

    `rosrun velma_task_cs_ros_interface test_jimp.py`

  * for head:

    `rosrun velma_task_cs_ros_interface test_head.py`
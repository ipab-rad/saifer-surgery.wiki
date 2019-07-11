# Instructions to run the system

_Two persons must be always be present to run the real robot, and one always within reach of E-STOP red button._

## Dual arm execution

#### 1. Use pendant (display) to activate the physical arm (both red and blue) 
- power on robot control system using "O" hw button
- click to initialize robot
- click to power on arm
- click to Start

#### 2. Launch the dual arm system
`roslaunch saifer_launch dual_arm.launch`

You should see: 

_You can start planning now_

and a set of grey collision objects for the table, ceiling and kinects appear in rviz. This script launches gripper drivers, force torque sensor and ur10 drivers, along with MoveIt trajectory following code and an rviz motion planning interface for both arms.

#### Interactive planing 

  1. Drag blue ball to target pose
  2. Switch to MotionPlanning plugin / Planning tab / Commands
  3. Click Plan button and see the result animation
  4. IF PLANNED MOTION IS TOO LARGE OR HAS COLLISION RISK THEN STOP / REPLAN!
  5. KEEP YOUR HAND ON RED E-STOP BUTTON OF THE ACTIVE ARM!
  6. MAKE SURE NO WRIST ROTATION IS IN PLAN!
  6. Click Execute button

## Single arm execution

Arms, pendants and control boxes have color stickers on them to identify the two arms:

* Blue arm (closer to window) - local IP 192.168.100.1
* Red arm (closer to door) - local IP 192.168.101.3

Using the following procedure you can control

#### 1. Use pendant (display) to activate the physical arm 
- power on robot control system using "O" hw button
- click to initialize robot
- click to power on arm
- click to Start

#### 2. Run the launch file for blue robot
`roslaunch saifer_launch blue.launch`

or 

`roslaunch saifer_launch red.launch` for the red robot.

NB: Only run one robot at a time using these launch scripts. Follow the dual arm instructions for both.

You should see: 

_You can start planning now_

This script launches the two finger gripper, force torque sensor and ur10 driver, along with MoveIt trajectory following code and an rviz motion planning interface.

#### Interactive planing 

  1. Drag blue ball to target pose
  2. Switch to MotionPlanning plugin / Planning tab / Commands
  3. Click Plan button and see the result animation
  4. IF PLANNED MOTION IS TOO LARGE OR HAS COLLISION RISK THEN STOP / REPLAN!
  5. KEEP YOUR HAND ON RED E-STOP BUTTON OF THE ACTIVE ARM!
  6. MAKE SURE NO WRIST ROTATION IS IN PLAN!
  6. Click Execute button

[Moveit tutorial](http://docs.ros.org/kinetic/api/moveit_tutorials/html/doc/quickstart_in_rviz/quickstart_in_rviz_tutorial.html)
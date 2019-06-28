# Instructions to run the system

Run the following commands in individual terminals, eg. using terminator split screen.

#### 0. ROS system init

`roscore`

_Always two persons must be present to run the real robot, and one always within reach of E-STOP red button._

## Single arms

Arms, pendants and control boxes have color stickers on them to identify the two arms:

* Blue arm (closer to window) - local IP 192.168.100.1
* Red arm (closer to door) - local IP 192.168.101.3

Using the following procedure you can control

#### 1. Use pendant (display) to activate the physical arm 
- power on robot control system using "O" hw button
- click to initialize robot
- click to power on arm
- click to Start

#### 2. Run UR driver with robot_ip of the robot you want to use (.100.1 or .101.3)
`roslaunch ur_modern_driver ur10_bringup.launch robot_ip:=192.168.100.1 [reverse_port:=192.168.100.4]`

You should see something like
```
[ INFO] [1561635778.398530069]: Connection established for 192.168.101.3:30002
[ INFO] [1561635778.400511340]: Starting ActionServer
[ INFO] [1561635778.400637506]: Trajectory thread started
```

#### 3. Run MoveIt planner
`roslaunch ur10_moveit_config ur10_moveit_planning_execution.launch`

You should see something like
```
[ INFO] [1561636003.970096069]: MoveGroup context using planning plugin ompl_interface/OMPLPlanner
[ INFO] [1561636003.970106938]: MoveGroup context initialization complete
You can start planning now!
```

#### 4. Run RViz for scene display and interactive planning interface
`rviz -d /opt/ros/kinetic/share/ur10_moveit_config/launch/moveit.rviz`


You should see something like

![RViz with UR](https://bitbucket-assetroot.s3.amazonaws.com/repository/pB4bBb/14031832-ariac_2019_moveit_labeled.png?Signature=5sEwkNMEHGc1XFhxHsUyErIOArs%3D&Expires=1561637996&AWSAccessKeyId=AKIAIQWXW6WLXMB5QZAQ)

#### Interactive planing 

  1. Drag blue ball to target pose
  2. Switch to MotionPlanning plugin / Planning tab / Commands
  3. Click Plan button and see the result animation
  4. IF PLANNED MOTION IS TOO LARGE OR HAS COLLISION RISK THEN STOP / REPLAN!
  5. KEEP YOUR HAND ON RED E-STOP BUTTON OF THE ACTIVE ARM!
  6. Click Execute button

[Moveit tutorial](http://docs.ros.org/kinetic/api/moveit_tutorials/html/doc/quickstart_in_rviz/quickstart_in_rviz_tutorial.html)

## Grippers

### 2-finger 85

Must be connected via USB directly to the control PC
`roslaunch robotiq_85_bringup robotiq_85.launch run_test:=false comport:=/dev/ttyUSB1`

You might need to change the USB port number. Set run_test:=true for Rviz demo.

### 3-finger

Connected via Ethernet directly to the control PC


## Dual arm configuration

Coming soon
...

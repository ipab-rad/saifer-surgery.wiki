# Instructions to run the system

Run the following commands in individual terminals, eg. using terminator split screen

ROS init

>  roscore

## Individual arms

Arms, pendants and control boxes have color stickers on them to identify the two arms:

* Blue arm (closer to window) - local IP 192.168.101.1
* Red arm (closer to door) - local IP 192.168.101.3

1. Use pendant (display) to activate the physical arm 
- power on robot control system using "O" hw button
- click to initialize robot
- click to power on arm
- click to Start

2. Run UR driver with robot_ip of the robot you want to use (.1 or .3)
> roslaunch ur_modern_driver ur10_bringup.launch robot_ip:=192.168.101.3 [reverse_port:=192.168.100.4]

You should see something like
```
[ INFO] [1561635778.398530069]: Connection established for 192.168.101.3:30002
[ INFO] [1561635778.400511340]: Starting ActionServer
[ INFO] [1561635778.400637506]: Trajectory thread started
```

3. Run MoveIt planner
> roslaunch ur10_moveit_config ur10_moveit_planning_execution.launch

You should see something like
```
[ INFO] [1561636003.970096069]: MoveGroup context using planning plugin ompl_interface/OMPLPlanner
[ INFO] [1561636003.970106938]: MoveGroup context initialization complete
You can start planning now!
```


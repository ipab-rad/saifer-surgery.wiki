## Hardware

### Connections interfaces/ Network setup

- UR10's connected on RedArm and BlueArm networks
- 2 Finger gripper is usb
- 3 Finger is ethernet
- see [Networks and interfaces](https://github.com/ipab-rad/saifer-surgery/wiki/Hardware-and-interfaces) for details.

** BlueArm cable is loose needs checking.

- USB port /dev/* files are renamed to avoid arbitrary numbering (add link how)

### Sensors 

- FT sensors are USB

- Realsense USB (sometimes needs unplugging and replugging for streaming to work)
- Start realsense camera using `roslaunch realsense2_camera rs_rgb.launch`
- Ultrasound (usb webcam [see here](https://github.com/ipab-rad/saifer-surgery/tree/master/src/saif_sensors/src/ultrasound_epiphan))
- Kinect (might work - still needs testing and lots of work - see [this](https://github.com/ipab-rad/saifer-surgery/tree/master/src/saif_sensors/src/))

### Repository notes

- Might get a compile failure in one robot driver (git checkout catkin)
- Master does velocity control, but no pendant
- Position-control-with-pendant, allows pendant ** position control needs maintenance around moveit

### Startup scripts

- See [folder here](https://github.com/ipab-rad/saifer-surgery/tree/master/src/saif_apps)

### Moveit + URDFs

Reconfigure urdfs
- Edit *.urdf.xacro
- xacro *.urdf.xacro > *.urdf
- `roslaunch moveit_setup_assistant setup_assistant.launch`
- Open folder dual_moveit, red_moveit, blue_moveit
- Don't overwrite dual_moveit_controller_manager.launch.xml as this points to custom controllers.yaml file for our setup

### Common Workflows 

- Moveit
- Teleop
- Kinesthetic (Force/ Torque sensors)
- Contour demos (Realsense camera)
- Ultrasound (Framegrabber)


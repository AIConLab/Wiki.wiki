## Setup

Ensure robot arm and gripper are powered on.

Take note of the robot arm's IP and port number. These can be viewed or changed in the settings. 
The the default IP for the arm is `192.168.131.40` and port `50002`. 
This should work unless the IP or port has been manually changed on the arm's tablet.

Ensure the UR tablet has a program with `External Control` program saved. It should show the correct IP and port number. The program can be seen in Figure 1. 
This is already done on our robot as `remote_control.urp`.

Ensure the control tablet is placed on the Remote Control mode. This is done by clicking the button shown in Figure 1.

### Troubleshooting

The lab's robot seems to take 5-10 minutes to appear in the networked devices.
You can call `sudo nmap -sn 192.168.131.0/24` until you see the device appear. 
If it doesn't appear, check the ethernet cable inside the husky.

![image](https://github.com/user-attachments/assets/47c53348-6fd5-4f27-b2a1-612b100072e2)
*Figure 1.  Button to click for changing control mode. Also shows the External Control program.*

## ROS1

To control the arm through ROS1 do the following:

Connect to the robot's computer either by forwarding the ROS_MASTER_URI or by directly SSHing into the robot.


### Arm

console 1:
```
roslaunch husky_ur_bringup husky_ur_bringup.launch
```

console 2:
```
rosservice call /ur/ur_hardware_interface/dashboard/load_program "filename: 'remote_control.urp'"

rosservice call ur/ur_hardware_interface/dashboard/play "{}"
```

where, `remote_control.urp` is the name of the program containing the remote control code on the UR5e tablet.

The `play` command may or may not receive a response in time. As long as you see "Running" on the UR5e tablet, then it should be okay.


Then you should see the joints topics
```
rostopic echo /ur/joint_states -n1
...

name:   
  - ur_arm_elbow_joint  
  - ur_arm_shoulder_lift_joint  
  - ur_arm_shoulder_pan_joint  
  - ur_arm_wrist_1_joint  
  - ur_arm_wrist_2_joint  
  - ur_arm_wrist_3_joint
```

where `-n1` will allow command to print just 1 message. 

If nothing appears for the joint state topic, then something is wrong and you will need to debug.

[arm_remote_control.qt](https://utsacloud-my.sharepoint.com/:v:/g/personal/jiannan_cai_utsa_edu/EbkRj8TfMrlMuok9V0vvyToBGlMVX56FMNvvTDCCeV0jzQ?e=3oG0uP) 

### Control Of The Arm

You should be able to send commands directly to the available joints or joint controllers at this point.

To verify functionality you can run the following GUI:

```bash
rosrun rqt_joint_trajectory_controller rqt_joint_trajectory_controller
```

Ensure your current setup has the capability to view the X11 server output.

If you are SSH'ing into the robot computer this can be accomplished by using the following ssh argument:

```bash
ssh -X your_robot_name@your.robot.IP
```


### Gripper

The gripper can also be controlled via ROS but has some details that should be mentioned. 

In our case the gripper connects directly the UR5e controller **NOT** the husky PC. 
The UR5e controller has special driver, URCap, installed which interfaces with the gripper. The URCap software for the grippers can be downloaded from here https://robotiq.com/support . You then copy the URcap file to the UR5e controller and reboot. This is already done on our robot.

Since the gripper connects directly to the UR5e, our Husky PC does not have a direct connection to the gripper so it can't use the Modbus RTU drivers. 
Instead we use the Modbus TCP communication which exposes a port that we can communicate with.
The default port seems to be `63352`. You can then use that port and the UR5e IP address in some code to communicate with the gripper.

The following ros package was developed to test the control. 
It's able to open and close and use the adaptive closing to grasp an object. 
I'll need to change some output code though since right now if it grasps on object when "close" called it returns FAIL -- but the grasping still works as expected.
https://github.com/jc-cr/robotiq_2f_85_modbus_tcp

console 1:
```
roslaunch robotiq_2f_85_modbus_tcp robotiq_2f_85_modbus_tcp_node.launch
```

console 2:
```
rosservice call /robotiq_2f_85_gripper_control/open
rosservice call /robotiq_2f_85_gripper_control/close
```

## Ref

 Differences between Modbus modes https://www.datexel.com/modbus-rtu-vs-modbus-tcp-what-are-the-differences.html

https://github.com/UniversalRobots/Universal_Robots_ROS_Driver/tree/master

https://sdurobotics.gitlab.io/ur_rtde/guides/guides.html#use-with-robotiq-gripper

Modbus gripper ref:
https://blog.robotiq.com/controlling-the-robotiq-2f-gripper-with-modbus-commands-in-python

code someone made:
https://gist.github.com/felixvd/d538cad3150e9cac28dae0a3132701cf


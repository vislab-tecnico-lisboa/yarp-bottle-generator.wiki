In the previous examples we connected toy applications (YARP motor interfaces) with ROS, allowing to control a fake robot and read motors connected to a control board. As in the tutorial example [YARP-ROS](https://github.com/vislab-tecnico-lisboa/yarp-bottle-generator/wiki/YARP-ROS-tutorial-case:-Reading-YARP-devices-from-ROS) we aim at sending a group of the motor encoder readings (implemented as a YARP interface), but in difference, we sent the encoder values to the ROS topic that represents the current state of the robot (`/joint_states`).
```INI
[general]
output_name = /vizzy_head/joint_states
to_ros = true
num_mux = 1
rate = 60
ros_msg_name = JointState
from_ros_topics = false

[mux1]
num_ports = 1
ports = /vizzy/head/state:o
function = deg_to_rad
verbose = false

[message]
num_fields = 5
1_type = msg
1_msg = header
2_type = list
2_msg = "neck_pan_joint", "neck_tilt_joint", "eyes_tilt_joint", "version_joint", "vergence_joint"
3_type = mux
3_mux = mux1
4_type = list
4_msg = 
5_type = list
5_msg =

[header]
num_fields = 3
1_type = counter
2_type = timestamp
3_type = single_value
3_msg = ""
```
The configuration file above reads a set of YARP ports and converts them into a [JointState ROS message](http://docs.ros.org/kinetic/api/sensor_msgs/html/msg/JointState.html) (`sensor_msgs/JointState`). The [generated program](https://github.com/vislab-tecnico-lisboa/vizzy/blob/master/vizzy_yarp_icub/src/modules/jointStatePublishers/vizzy_head.cpp) reads from the YARP port `/vizzy/head/state:o` (six floating point numbers) and creates a JointState message (a data structure with a header, the joint names, their corresponding positions, velocities and efforts) published on the ROS topic `/vizzy_head/joint_states`. After reading the port, the program converts the angles to radians, and fills up the positions array of the JointState message with the converted values. The rest of the message contains the joint names and empty velocities and efforts. The generated code allows to visualize in Rviz (ROS) the [URDF model of Vizzy aligned with the real robot](https://www.youtube.com/watch?v=dRPhxMpmF-Y\&list=PLU2313o-fhv0z6PHrUfwepmELlEo3Yn7S\&index=1).

The file contains four sections: [general], [mux1], [message] and [header]. The general section describes:

* The source/destination middlewares flags (`from_ros_topics=false`,`to_ros = true`). In this case we send from YARP ports to ROS topics. 
* The output entity name (string `output_name`), in this case a ROS topic.
* The number of hubs (integer `num_mux`), in this case 1.
* The rate of execution of the generated code (number `rate`), in this case 60Hz.
* The ROS message name (string `ros_msg_name`), for ROS to know what type to expect.

The subsequent sections of the configuration file describe each of the hubs, which in this example is only one (`mux1`). The hub attributes are: 

* Number of ports (integer `num_ports = 1`)
* Name of the ports/topics (string `ports = /vizzy/head/state:o`). For several ports the user writes comma separated names.
* Converter function (string `function = deg_to_rad`), which converts the read encoder angles from degrees to radians.
* Verbose flag (string `verbose = false`), in case the user wants to print on the screen the values red by the hub

The rest of the file describes how the output's structure is built. The section `message` needs to know the number of types (integer `num_fields`), which is this case is the number of fields of [sensor_msgs/JointState](http://docs.ros.org/api/sensor_msgs/html/msg/JointState.html). Then, for each type in the message there are two attributes: `type` and `msg`, as follows:

* The first type `1\_type = msg` corresponds to the [ROS message header](http://docs.ros.org/api/std_msgs/html/msg/Header.html) `1_msg = header`. This message has to be defined in the configuration file, as can be seen in the following section `[header]`.
* The second type `2_type = list` is an array of strings, which corresponds to the `string[] name` field of the JointState message. The values are given by `2_msg`.
* The third type `3_type = mux` comes from a hub, which in this case is `3_mux = mux1`. This corresponds to the `float64[] position` field of the JointState message.
* The remaining two types are empty lists, which means that we do not have access to the velocities and efforts of the joints. These correspond to fields `float64[] velocity` and `float64[] effort` of the JointState message.

The last section of the file (`[header]`), configures the generation of a [ROS message Header](http://docs.ros.org/api/std\_msgs/html/msg/Header.html) with the following fields:

* `1_type = counter`, a sequential number that represents the id of the message.
* `2_type = timestamp`, that stores the time of generation.
* `3_type = single_value`, a constant value that represents the id of the robot kinematics frame. In this case is empty (`3_msg = ""`) because is not attached to any particular frame.

The extended version of the example presented in this section reads all the 28 joints of Vizzy's upper body from 4 YARP ports and sends one [ROS message containing all of them](https://github.com/vislab-tecnico-lisboa/yarp-bottle-generator/blob/master/app/vizzy\_upper\_body.ini).

The following configuration file:
```
[general]
output_name = /fakebot/motor/rpc:i
to_ros = false
num_mux = 1
rate = 60
from_ros_topics = true

[mux1]
num_ports = 1
ports = /fakebot_motor_control_ros
function = none
verbose = true

[message]
num_fields = 3
1_type = single_value
1_msg = "set"
2_type = single_value
2_msg = "pos"
3_type = mux
3_mux = mux1
```
shows how to read the ROS message MotorControl:
```
int32 joint
float64 angle
```
from a ROS topic, converting the message into a YARP Bottle that commands a motor of the fakebot robot (The [yarp_bottle_generator_ros_examples repository](https://github.com/vislab-tecnico-lisboa/yarp_bottle_generator_ros_examples) explains how to run the fakerobot). The generated program reads the joint and angle values from the topic `/fakebot_motor_control_ros`, then sending the command `set pos joint angle` to the RPC YARP port `/fakebot/motor_rpc:i`.  The main differences with respect to [YARP-ROS tutorial](https://github.com/vislab-tecnico-lisboa/yarp-bottle-generator/wiki/YARP-ROS-tutorial-case:-Reading-YARP-devices-from-ROS) are:

* The general section has the flags `to_ros = false` and `from_ros_topics = true`.
* No converter function applied to the hub (`function = none`)
* The [message] generated has two string values that are constant (`1_msg` and `2_msg`)


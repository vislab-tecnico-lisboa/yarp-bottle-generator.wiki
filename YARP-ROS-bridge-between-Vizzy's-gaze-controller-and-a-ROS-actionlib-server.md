The following configuration file
```INI
[general]
output_name = /fixation_point
to_ros = true
num_mux = 1
rate = 60
ros_msg_name = geometry_msgs/PointStamped
from_ros_topics = false

[mux1]
num_ports = 1
ports = /iKinGazeCtrl/x:o
function = none
verbose = false

[message]
num_fields = 2
1_type = msg
1_msg = header
2_type = mux
2_mux = mux1

[header]
num_fields = 3
1_type = counter
2_type = timestamp
3_type = single_value
3_msg = "base_link"
```
creates a bridge from YARP to ROS. In this case the [generated code](https://github.com/vislab-tecnico-lisboa/vizzy/blob/master/vizzy_yarp_icub/src/examples/iKinGaze_ROS_bridge/fixationPointStatusBridge.cpp) reads the current fixation point of Vizzy's gaze controller from a YARP port and convert it to a ROS message ([geometry_msgs/PointStamped](http://docs.ros.org/kinetic/api/geometry_msgs/html/msg/PointStamped.html)). The goals of this bridge are visualization and interaction with the controller via a ROS [actionlib server](http://wiki.ros.org/actionlib). The important things to note when comparing with the tutorial use-cases are the following:

* The message generated (geometry_msgs/PointStamped).
* No converter function applied to the hub (`function = none`)
* The frame id of the header section has a non-empty value (`3_msg = "base_link"`)


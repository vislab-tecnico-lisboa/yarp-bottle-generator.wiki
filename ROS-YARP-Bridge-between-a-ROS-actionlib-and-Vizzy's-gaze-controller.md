```INI
[general]
output_name = /iKinGazeCtrl/xd:i
to_ros = false
num_mux = 1
rate = 60
from_ros_topics = true

[mux1]
num_ports = 1
ports = /fixation_point_goal_ros
function = none
verbose = true

[message]
num_fields = 1
1_type = mux
1_mux = mux1
```
The configuration file above shows a ROS-YARP example. In this case the [generated code](https://github.com/vislab-tecnico-lisboa/vizzy/blob/master/vizzy_yarp_icub/src/examples/iKinGaze_ROS_bridge/fixationPointActionBridge.cpp) reads target fixation points (`geometry_msgs/Point` [message](http://docs.ros.org/hydro/api/geometry_msgs/html/msg/Point.html)) from a ROS topic and send them to Vizzy's gaze controller YARP port as an array of three floating point numbers. 

The goal of this bridge is to control Vizzy's gaze using the [move_robot](https://github.com/vislab-tecnico-lisboa/move_robot), a ROS actionlib implementation. The main points to remark are:

* The general section has the flags `to_ros = false` and `from_ros_topics = true`.
* The hub (`mux1`) reads from a ROS topic (`ports = /fixation_point_goal_ros`)
* In this case the message built just contains the hub (`mux1`), being sent to the YARP port (`/iKinGazeCtrl/xd:i`)

The code generated in this subsection and the previous one is currently running on a pedestrian following application, where [Vizzy moves the mobile base and its head to follow a person](https://www.youtube.com/watch?v=nzqr0lA4V2I\&list=PLU2313o-fhv0z6PHrUfwepmELlEo3Yn7S\&index=2).

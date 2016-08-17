The following configuration file:
```INI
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
from a ROS topic, converting the message into a YARP Bottle that commands a motor of the fakebot robot (The [yarp_bottle_generator_ros_examples repository](https://github.com/vislab-tecnico-lisboa/yarp_bottle_generator_ros_examples) explains how to run the fakerobot).

```C++
#include <iostream>
#include <yarp/os/all.h>
#include <math.h>
using namespace yarp::os;
int main(int argc, char *argv[]) {
  Network yarp;
  /*Creation of the reading inputs’ port*/
  BufferedPort<Bottle> receiverBuff1Mux1;
  receiverBuff1Mux1.setReadOnly();
  bool receiver1Mux1Ok = receiverBuff1Mux1.open("/fakebot motor control ros@/mux1/receiver1");
  /*Creation of the writing output port*/
  Port outputPort;
  outputPort.setWriteOnly();
  bool outputOk = outputPort.open("/writeBuff ");
  /*while loop that gurantees that the bridge gets connected to all input ports*/
  std::cout << "Waiting for output..." << std::endl;
  bool connectSuccess = false;
  while(!connectSuccess) {
    connectSuccess = yarp.connect(" /writeBuff", "/fakebot/motor/rpc:i");
    Time::delay(1);
    std::cout << ".\n";
  }
  std::cout << "Connection successfuly established." << std::endl;
  int counter = 0;
  /*while loop that reads the inputs, converts data and write output*/
  while(true){
    Bottle* reading1Mux1 = receiverBuff1Mux1.read();
    Bottle mux1;
    /*No conversions*/
    for(int i = 0; i < reading1Mux1->size(); i++) {
      mux1.add(reading1Mux1->get(i));
    }
    for(int i = 0; i < mux1.size(); i++) {
      std::cout << "Dummy break. Sorry for my laziness." << std::endl;
      break;
    }
    /* Creation and storage of data in the output Bottle */
    double timestamp = (double) Time::now();
    Bottle message = Bottle();
    message.add("set");
    message.add("pos");
    for(int i = 0; i < mux1.size(); i++) {
      message.add(mux1.get(i));
    }
    /* Writing the Bottle to the output port */
    outputPort.write(message);
    counter++;
    /* Delay provided by the rate configuration parameter */
    Time::delay(0.016666666666666666);
  }
  return 0;
}
```
The generated program shown above reads the joint and angle values from the topic `/fakebot_motor_control_ros`, then sending the command `set pos joint angle` to the RPC YARP port `/fakebot/motor_rpc:i`.  The main differences with respect to [YARP-ROS tutorial](https://github.com/vislab-tecnico-lisboa/yarp-bottle-generator/wiki/YARP-ROS-tutorial-case:-Reading-YARP-devices-from-ROS) are:

* The general section has the flags `to_ros = false` and `from_ros_topics = true`.
* No converter function applied to the hub (`function = none`)
* The [message] generated has two string values that are constant (`1_msg` and `2_msg`)


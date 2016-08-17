# Welcome to the yarp-bottle-generator wiki!
Here you find all the use-cases of the software developed at this repository:

1. [YARP-ROS tutorial case](https://github.com/vislab-tecnico-lisboa/yarp-bottle-generator/wiki/_new#yarp-ros-tutorial-case-reading-yarp-devices-from-ros): Reading YARP devices from ROS
2. ROS-YARP tutorial case: Controlling YARP devices from ROS
3. Generation of a ROS message (Joint State) for the robot Vizzy
4. YARP-ROS Bridge between Vizzy's gaze controller YARP module and a ROS actionlib
5. ROS-YARP Bridge between a ROS actionlib and Vizzy's gaze controller YARP module

## YARP-ROS tutorial case: Reading YARP devices from ROS

```
[general]
output_name = /motors_inertial_port
to_ros = true
num_mux = 2
rate = 60
ros_msg_name = MotorsInertial
from_ros_topics = false

[mux1]
num_ports = 1
ports = /dummy_head/state:o,
function = deg_to_rad
verbose = false

[mux2]
num_ports = 1
ports = /inertial
function = none_double
verbose = false
	
[message]
num_fields = 2
1_type = mux
1_mux = mux2
2_type = mux
2_mux = mux1
```
The configuration file above shows how to read two YARP ports and converting them into a MotorsInertial ROS message:
```
float64[] inertial
float64[] encoders
```
The generated C++ is as follows:
```
#include <iostream>
#include <yarp/os/all.h>
#include <math.h>
using namespace yarp::os;
int main(int argc, char *argv[]) {
    Network yarp;
    /*Creation of the reading inputs’ ports*/
    BufferedPort<Bottle> receiverBuff1Mux1;
    bool receiver1Mux1Ok = receiverBuff1Mux1.open("/yarp ros tutorial/mux1/receiver1");
    BufferedPort<Bottle> receiverBuff1Mux2;
    bool receiver1Mux2Ok = receiverBuff1Mux2.open("/yarp ros tutorial/mux2/receiver1");
    /*Creation of the writing output port*/
    Port outputPort;
    outputPort.promiseType(Type::byNameOnWire("MotorsInertial"));
    outputPort.setWriteOnly();
    bool outputOk = outputPort.open("/motors inertial port@/yarp/yarp ros tutorial");
    bool allConnected = false;
    std::vector<std::vector<bool> > portsConnected;
    portsConnected.resize(2);
    int totalConnections=0;
    portsConnected[0].resize(1);
    portsConnected[0].assign(1,false);
    totalConnections += 1;
    portsConnected[1].resize(1);
    portsConnected[1].assign(1,false);
    totalConnections += 1;
    /*while loop that gurantees that the bridge gets connected to all input ports*/
    while (!allConnected){
        int connectedNumber=totalConnections;
        if (!portsConnected[0][1]){
            portsConnected[0][1] = yarp.connect("/dummy head/state:o,", receiverBuff1Mux1.getName());
            if (!portsConnected[0][1])
                connectedNumber--;
        }
        if (!portsConnected[1][1]){
            portsConnected[1][1] = yarp.connect("/inertial", receiverBuff1Mux2.getName());
            if (!portsConnected[1][1])
            connectedNumber--;
        }
        if (connectedNumber == totalConnections)
            allConnected = true;
        std::cout << ".\n";
        Time::delay(1);
    }
    int counter = 0;
    /*while loop that reads the inputs, converts data and write output*/
    while(true){
        Bottle* reading1Mux1 = receiverBuff1Mux1.read();
        Bottle* reading1Mux2 = receiverBuff1Mux2.read();
        Bottle mux1;
        Bottle mux2;
        for(int i = 0; i < reading1Mux1->size(); i++) {
            mux1.add(reading1Mux1->get(i));
        }
        for(int i = 0; i < reading1Mux2->size(); i++) {
            mux2.add(reading1Mux2->get(i));
        }
        /*Converting from degrees to radians*/
        for(int i = 0; i < mux1.size(); i++) {
            mux1.get(i) = mux1.get(i).asDouble() / (180/3.1415926);
        }
        /*Converting from string to double*/
        for(int i = 0; i < mux2.size(); i++) {
            mux2.get(i) = mux2.get(i).asDouble()
        }
        /* Creation and storage of data in the output Bottle */
        double timestamp = (double) Time::now();
        Bottle message = Bottle();
        Bottle& list_1 = message.addList();
        for(int i = 0; i < mux2.size(); i++) {
            list_1.add(mux2.get(i));
        }
        Bottle& list_2 = message.addList();
        for(int i = 0; i < mux1.size(); i++) {
            list_2.add(mux1.get(i));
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

The program above reads from the YARP ports `/dummy_head/state:o` and `/inertial` and creates a MotorsInertial message , which is published on the ROS topic `/motors_inertial_port`. After reading data from the ports, the program converts the angles to radians, and fills up the arrays `inertial` and `encoders` of the MotorsInertial message with the converted values.

The configuration file contains four sections: [general], [mux1], [mux2] and [message]. The general section describes:
* The output entity name (string `output_name`), in this case a ROS topic.
* The source/destination middlewares flags (`from_ros_topics=false`,`to_ros = true`). In this case we send from YARP ports to ROS topics. 
* The number of hubs (integer `num_mux`), in this case 2.
* The rate of execution of the generated code (number `rate`), in this case 60Hz.
* The ROS message name (string `ros_msg_name`), for ROS to know what type to expect.

The subsequent sections of the configuration file describe each of the hubs, which in this example are two (`mux1` and `mux2`). The hub attributes are: 
* Number of ports (integer `num_ports = 1`} for both hubs)
* Name of the ports/topics (string `ports = /dummy_head/state:o` for mux1 and `ports = /inertial` for mux2). For several ports the user writes comma separated names.
* Converter function `function = deg_to_rad` for mux1 , which converts the read encoder angles from degrees to radians. The converter function of mux 2, `function = none_double` parses the coming data as a floating point number.
* Verbose flag (string `verbose = false`), in case the user wants to print on the screen the values red by the hub

The rest of the file describes how the output's structure is built. The section `message` needs to know the number of types (integer `num\_fields`), which is this case is the number of fields of `MotorsInertial`. In this simple example, each field corresponds to the data stored by the hub, so we just need to define: `type` and `mux`, as follows:

* The first type `1_type = mux` corresponds to the data stored in a hub. In order to know which hub corresponds to this field, the line `1_mux = mux2` assigns the data from the inertial sensor.
* The second type `2_type = mux` and `2_mux = mux1` assigns the data from the motors to the second field of the message.

The code guarantees that there is successful connection to all the YARP input ports, waiting until all the YARP ports are connected to the bridge ports. If the code connects to all the inputs, moves to a loop that: (i) reads the input data, (ii) build the output message and (iii) sends the message. It is important to remark that for the output port is not necessary to check the connection status, because ROS automatically connects the publisher to the subscriber as soon as they are available.
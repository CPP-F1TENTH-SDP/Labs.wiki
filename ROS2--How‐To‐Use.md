**_NOTE: This tutorial uses the IRON version of ROS2. Most thing ARE the same, but certain commands like /opt/ros/iron/setup.bash will be different_**. The ROS2 website has tutorials with all of these various versions. This guide hopes to make sense of certain terminology and commands.

## Introduction:
* This is the website with EVERYTHING you need to know about ROS2: https://docs.ros.org/en/iron/index.html. The information on this document is for further explanation of concepts that you will learn on the website. It is HIGHLY recommended that you follow the tutorials and how-to guides.
* First, you need actually to install ROS 2 on a Linux environment. Follow the instructions in the Installation section of the website. At the time this document is being written, we are using the Iron version of ROS 2. Make sure that the demo_nodes_py listener and demo_nodes_cpp talker work and can communicate with one another before continuing to the tutorials.
* You need to run source /opt/ros/iron/setup.bash to set up the ROS 2 environment or else ROS 2 commands won’t work. This needs to be done for every new terminal window.

## Nodes:
* A node is like a small unit of work or a functional block that helps in performing tasks within a robotic system. Think of it as a small program or module that can do specific things, like controlling a motor, processing sensor data, or performing calculations. Nodes communicate with each other by sending messages, allowing them to share information and work together to accomplish complex tasks.
* ros2 node list  
  * shows all active nodes
* ros2 run <node_name>. Ex: ros2 run turtlesim turtle_teleop_key
  * Runs whatever node you want
* ros2 run turtlesim turtlesim_node --ros-args --remap __node:=my_turtle
This is for Remapping. Allows to reassign default node properties like node name, topic name, service name, etc., to custom values
This is useful when you need multiple versions of a node and want a way to keep track of which is which.
* ros2 node info </node_name>. Ex: ros2 node info /my_turtle
This will return a list of subscribers, publishers, services, and actions. These will be talked about more later.

## Topics & RQT Graph
* Publishers are in charge of sending data from a node to a topic. For example, a camera node in a robot might act as a publisher, continuously sending image data captured by the camera onto a topic named "/camera/image".
* Topics are channels that connect publishers and subscribers. A topic essentially holds the data that a publisher sends out. Topics don’t have to only be one-to-one communication; they can be one-to-many, many-to-one, or many-to-many.
* Subscribers are entities that receive the data from topics. They perform actions based on specific data, like updating the position of a robot based on LiDAR data from a topic.
* In summary, publishers publish data onto topics, topics serve as communication channels for message passing, and subscribers receive data from topics. This decoupled communication mechanism enables flexible and modular design in ROS 2 systems, allowing components to interact seamlessly while maintaining loose coupling.
![Topic-SinglePublisherandSingleSubscriber](https://github.com/CPP-F1TENTH-SDP/Labs/assets/135290411/6ac11357-0356-4a7b-8761-26a5bcf4cec5)
* rqt_graph
  * This command visualizes nodes, topics, and the connections between them
![Capture](https://github.com/CPP-F1TENTH-SDP/Labs/assets/135290411/23690d57-9259-4b5e-8335-57d7f8f0edcc)
In the example above, we have two nodes running (/turtlesim & /teleop_turtle). You can see that /teleop_turtle publishes information to the topic /cmd_vel which holds user input data that controls the turtle’s movement.That topic then sends its data to the subscriber /turtlesim which updates the turtle's location.
ros2 topic echo <topic_name>. Ex: ros2 topic echo /turtle1/cmd_vel
This command shows what data is being published to a topic. In the case of /cmd_vel, nothing will be shown because it is waiting for user input. When the turtle is moved around a bit, then it will show the data.
If you return to the rqt graph, it will show a new node that is subscribed to cmd_vel. This new node is the echo command.
ros2 topic info <topic_name>. Ex. ros2 topic info /turtle1/cmd_vel
This command returns information like type, publisher count, and subscriber count
 ros2 topic list -t
Tells us what message type is used on each topic
For example, cmd_vel has a type geometry_msgs/msg/Twist
This means that in the package geometry_msgs there is a msg called Twist
ros2 interface show <type>. Ex: ros2 interface show geometry_msgs/msg/Twist
Run this to learn the details about the type
ros2 topic pub <topic_name> <msg_type> '<args>'
For publishing data on a topic directly
args is the actual data you want to send
Ex: ros2 topic pub --once /turtle1/cmd_vel geometry_msgs/msg/Twist "{linear: {x: 2.0, y: 0.0, z: 0.0}, angular: {x: 0.0, y: 0.0, z: 1.8}}"
The --once is optional and makes it only publish once
Replacing --once with --rate 1 will publish the command in a steady stream at 1 Hz.
ros2 topic hz <topic_name>. Ex: ros2 topic hz /turtle1/pose
Shows the rate at which the node is publishing to the topic





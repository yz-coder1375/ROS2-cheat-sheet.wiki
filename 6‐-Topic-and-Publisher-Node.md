Topics are named channels over which data can be exchanged. They facilitate communication between different parts of a robot system by allowing nodes to publish and subscribe to messages.

Here are some key points about ROS 2 topics:

## Publish/Subscribe Model:

*  **Publisher**: A node that produces messages and sends them to a specific topic.
*  **Subscriber**: A node that receives messages from a specific topic.


<figure>
<p align="center">
<img width="400" alt="" src="https://github.com/user-attachments/assets/1fed1b47-2aaf-4da4-a5b8-d41ad44e164f">
</p>
</figure>

**Message Types:** Each topic has a specific message type. For example, a topic might use a message type designed to hold sensor data, control commands, or status updates.

## Write a publisher node with example interface
Here we just write a simple publisher which publishes the simple message on a topic and we use example interface.
To do so we create a python file in `~/your_ws/src/your_pkg/your_pkg` and make it executable.


Here we have a sample of this code :
```
#!/usr/bin/env python3
import rclpy
from rclpy.node import Node
from example_interfaces.msg import String # this is our example interface


class RobotNewsStationNode(Node): 
    def __init__(self):
        super().__init__("robot_news_station") 

        self.publisher_ = self.create_publisher(String, "robot_news", 10)
        self.timer_ = self.create_timer(0.5, self.publish_news)
        self.get_logger().info("robot news station has been started")

    def publish_news(self):
        msg = String()
        msg.data = "Hello" #we have "data" from this command in CLI: ros2 interface show example_interfaces/msg/String
        self.publisher_.publish(msg)

def main(args=None):
    rclpy.init(args=args)
    node = RobotNewsStationNode() 
    rclpy.spin(node)
    rclpy.shutdown()


if __name__ == "__main__":
    main()
```
> **NOTE:** we just need to add the publisher address to the entry points of the **setup.py** file in the pkg directory.

> **NOTE:** As we are using example_interfaces for our publisher we need to add the dependency in **package.XML** file.

Here is how we should add the dependencies in the XML file:
```
<?xml version="1.0"?>
<?xml-model href="http://download.ros.org/schema/package_format3.xsd" schematypens="http://www.w3.org/2001/XMLSchema"?>
<package format="3">
  <name>my_py_pkg</name>
  <version>0.0.0</version>
  <description>TODO: Package description</description>
  <maintainer email="kamiab.yazdi75@gmail.com">kamiab</maintainer>
  <license>TODO: License declaration</license>

  <depend>rclpy</depend>
  <depend>example_interfaces</depend>

  <test_depend>ament_copyright</test_depend>
  <test_depend>ament_flake8</test_depend>
  <test_depend>ament_pep257</test_depend>
  <test_depend>python3-pytest</test_depend>

  <export>
    <build_type>ament_python</build_type>
  </export>
</package>
```

Finally we can build our package using colcon and run the publisher node.
> Make sure that you have sourced the .bashrc file

### Some CLI commands for topics 
* Running the `ros2 topic list` command in a new terminal will return a list of all the topics currently active in the system:
```
/parameter_events
 /robot_news
 /rosout
```
* `ros2 topic list -t` will return the same list of topics, this time with the topic type appended in brackets:
```
/parameter_events [rcl_interfaces/msg/ParameterEvent]
/robot_news [example_interfaces/msg/String]
/rosout [rcl_interfaces/msg/Log]
```


* We can listen to the topic using:

```
ros2 topic echo topic_name
```

* We can find about the interfaces structure by:(example)

```
ros2 interface show example_interfaces/msg/String
```

* Topics don’t have to only be one-to-one communication; they can be one-to-many, many-to-one, or many-to-many. Another way to look at this is running:
```
ros2 topic info /<topic_name>
```
you will get s.th like this:

```
Type: example_interfaces/msg/String
Publisher count: 1
Subscription count: 0

```

* After having the message structure, you can publish data to a topic directly from the command line using:

```
ros2 topic pub <topic_name> <msg_type> '<args>'
```

* You can view the rate at which data is published using:
```
ros2 topic hz /topic_name
```


### Subscriber Node
To write a subscriber node you should do as follows:

1. Create the python file in `~/your_ws/src/pkg_name/pkg_name/`.
2. Make it executable.
3. Make sure that you have included interface in the **package.XML** file.
4. make sure that you have installed the file in the **setup.py** file.

Here is an example of a subscriber node:

```
#!/usr/bin/env python3
import rclpy
from rclpy.node import Node
from example_interfaces.msg import String


class SmartPhoneNode(Node): 
    def __init__(self):
        super().__init__("smartphone") 
        self.subscriber_ = self.create_subscription(String, "robot_news", self.callback_robot_news, 10) #here we should enter topic name
        self.get_logger().info("smartphone has been started")

    def callback_robot_news(self, msg):
        self.get_logger().info(msg.data)




def main(args=None):
    rclpy.init(args=args)
    node = SmartPhoneNode() 
    rclpy.spin(node)
    rclpy.shutdown()


if __name__ == "__main__":
    main()
```
# Service
When nodes communicate using services, the node that sends a request for data is called the **Client** node, and the one that responds to the request is the **Service** node. The structure of the request and response is determined by a **.srv** file.

<figure>
<p align="center">
<img width="500" alt="" src="https://github.com/user-attachments/assets/23ab7242-0811-4a1f-b243-6573d36c2ed5">
</p>
</figure>

Here is a sample service in which receives two integers and give us the sum as the response:

```
#!/usr/bin/env python3
import rclpy
from rclpy.node import Node
from example_interfaces.srv import AddTwoInts

class AddTwoIntsServerNode(Node): 
    def __init__(self):
        super().__init__("add_two_ints_server") 
        self.server_ = self.create_service(
            AddTwoInts, "add_two_ints", self.call_back_add_two_ints)
        self.get_logger().info("add two ints server has been started")


    def call_back_add_two_ints(self, request, response):
        response.sum = request.a + request.b
        self.get_logger().info(
            str(request.a)+" + "+str(request.b)+" = "+str(response.sum))
        return response
    
def main(args=None):
    rclpy.init(args=args)
    node = AddTwoIntsServerNode() 
    rclpy.spin(node)
    rclpy.shutdown()


if __name__ == "__main__":
    main()
```

## Some NOTES:

1. Make sure that you have included the dependencies for the srv interface in **package.XML** files.
2. Make sure to install the node in the **Setup.py** file.
3. build the ws using colcon.
4. we can get information needed about srv interface using `ros2 interface show example_interfaces/srv/AddTwoInts`


## Send a request using CLI

We can send a request using the terminal as bellow:
```
ros2 service call /add_two_ints example_interfaces/srv/AddTwoInts "{a: 3, b: 4}"

```

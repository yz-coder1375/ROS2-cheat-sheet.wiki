# Write a Node

To write a Node you need to go to this directory:

```
cd your_ws/src/your_pkg/your_pkg
```
Then you should make your python file as this:
```
touch your_file_name.py
```
Then make the python file executable:

```
chmod +x your_file_name.py
```

Here is a sample and template of a simple Node:

```
#!/usr/bin/env python3
import rclpy
from rclpy.node import Node


class MyCustomNode(Node): # MODIFY NAME
    def __init__(self):
        super().__init__("node_name") # MODIFY NAME


def main(args=None):
    rclpy.init(args=args)
    node = MyCustomNode() # MODIFY NAME
    rclpy.spin(node)
    rclpy.shutdown()


if __name__ == "__main__":
    main()
```

# Install the node

To run the node from a terminal using `ros2 run` we need to install it. So we just need to add the node address to the **entry points** of the **setup.py** file in the pkg directory. Sample of a setup.py file is as bellow:
```
from setuptools import find_packages, setup

package_name = 'my_py_pkg'

setup(
    name=package_name,
    version='0.0.0',
    packages=find_packages(exclude=['test']),
    data_files=[
        ('share/ament_index/resource_index/packages',
            ['resource/' + package_name]),
        ('share/' + package_name, ['package.xml']),
    ],
    install_requires=['setuptools'],
    zip_safe=True,
    maintainer='kamiab',
    maintainer_email='kamiab.yazdi75@gmail.com',
    description='TODO: Package description',
    license='TODO: License declaration',
    tests_require=['pytest'],
    entry_points={
        'console_scripts': [
            "py_node = my_py_pkg.my_node_name:main"
        ],
    },
)

```
After installing the node you should have an executable file with the name of your executable in this directory: `~/your_ws/install/your_pkg/lib/your_pkg`
## Run the NODE
You first need to build the ws:
```
colcon build
```
And then you can finally run the node using package name and node name:
```
ros2 run my_py_pkg py_node
```

### Sample of a counter node 

```
#!/usr/bin/env python3
import rclpy
from rclpy.node import Node


class MyNode(Node):

    def __init__(self):
        super().__init__("py_test")
        self.counter_ = 0
        self.get_logger().info("Hello ROS2")
        self.create_timer(0.5, self.timer_callback)

    def timer_callback(self):
        self.counter_ += 1
        self.get_logger().info("Hello " + str(self.counter_))


def main(args=None):
    rclpy.init(args=args)
    node = MyNode()
    rclpy.spin(node)
    rclpy.shutdown()


if __name__ == "__main__":
    main()
```

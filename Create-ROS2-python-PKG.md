For creating your pkg you should go to the src directory in you ws:

```
cd your_ws/src
ros2 pkg create my_py_pkg --build-type ament_python --dependencies rclpy
```

After creating the pkg you need to build the ws using colcon. So go to the ws:

```
cd your_ws
colcon build
```

If you have an error you need to change the version of setuptools.

so run :
```
pip3 list | grep setuptools
```
If the version was not 58.2.0 we need to downgrade the version:
```
pip3 install setuptools==58.2.0
```
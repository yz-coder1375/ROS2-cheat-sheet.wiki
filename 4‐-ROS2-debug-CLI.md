# List of the commands we can use for debugging in CLI:
### To run a node:
```
ros2 run pkg_name executable_name
```
### To list the running nodes:
```
ros2 node list
```
### To get info from a running node:
```
ros2 node info /node_name 
```
### To change a node name at runtime and for example run it multiple times:
```
ros2 run pkg_name executable_name --ros-args --remap __node:=new_name
```

### Auto completion for colcon
To have auto completion in CLI for colcon you need to source **colcon-argcomplete.bash** and to do that in every terminal:

```
gedit .bashrc
```

Add this to the .bashrc file:

```
source /usr/share/colcon_argcomplete/hook/colcon-argcomplete.bash
```

### To build the whole WS you should be in the WS directory and run:

```
colcon build
```

### To build just a selected package in the WS:

```
colcon build --packages-select my_pkg_name
```
### SYMLINK
If you don't want to build the package every time you change a python code, you need to build the WS or package as bellow:
```
colcon build --symlink-install
```
**Make sure that your code file is executable if it's not, make it executable using**  `chmod +x file_name.py`

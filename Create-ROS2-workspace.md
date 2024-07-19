first you need to make a directory using:

```
mkdir your_ws
```

then you need to build the directory using **colcon** :

```
cd your_ws
```
```
colcon build
```

after build you will have 3 directories **build, install, log** and **src**. In the _install_ folder you have **setup.bash** file. You need to source this **setup.bash** file every time you open a terminal. Or you can source it in **.bashrc** file. to do this go to the home directory and open the .bashrc file:
```
cd ~
gedit .bashrc
```

Add this to the file :

```
source ~/your_ws/install/setup.bash
```

save the file and your workspace is ready
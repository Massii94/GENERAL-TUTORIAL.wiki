# ROS TUTORIAL
1- Setup your sources.list
```
sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'
```

2- Set up your keys
```
sudo apt-key adv --keyserver 'hkp://keyserver.ubuntu.com:80' --recv-key C1CF6E31E6BADE8868B172B4F42ED6FBAB17C654
```

3- Installation
```
sudo apt update
sudo apt install ros-melodic-desktop-full
```

4- Environment setup
```
echo "source /opt/ros/melodic/setup.bash" >> ~/.bashrc
source ~/.bashrc
```

5- Dependencies for building packages
```
sudo apt install python-rosdep python-rosinstall python-rosinstall-generator python-wstool build-essential
```

6- Initialize rosdep
```
sudo apt install python-rosdep
sudo rosdep init
rosdep update
```
useful link (compatiblity):
https://www.ros.org/reps/rep-0003.html

7- Launch Realsence2 in ros (ubuntu)
```
sudo apt-get install ros-$ROS_DISTRO-realsense2-camera
roslaunch realsense2_camera rs_camera.launch

useful link:
https://github.com/IntelRealSense/realsense-ros
```
8- To change the size of the image released from realsense2 camera when run ros launch
```
roslaunch realsense2_camera rs_camera.launch align_depth:=true depth_width:=1280 depth_height:=720 depth_fps:=15 color_width:=1280 color_height:=720 color_fps:=15 
```
# Installation
- [Ubuntu install of ROS Melodic](http://wiki.ros.org/melodic/Installation/Ubuntu)
- Setup your sources.list
```
sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'
```
- Set up your keys
```
sudo apt-key adv --keyserver 'hkp://keyserver.ubuntu.com:80' --recv-key C1CF6E31E6BADE8868B172B4F42ED6FBAB17C654
```
- Installation
```
sudo apt update
sudo apt install ros-melodic-ros-base
```
- for jetson-inference
```
sudo apt-get install ros-melodic-image-transport
sudo apt-get install ros-melodic-image-publisher
sudo apt-get install ros-melodic-vision-msgs
```
```
```
# Links
- [Install ROS on Jetson Nano](https://www.jetsonhacks.com/2019/10/23/install-ros-on-jetson-nano/)
- https://github.com/dusty-nv/ros_deep_learning
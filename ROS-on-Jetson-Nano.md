# Installation
## Ubuntu
- Jetson Nano Headless Setup
```
sudo apt-get install screen
sudo screen /dev/ttyACM0 115200
```
## ROS Melodic
- [Ubuntu install of ROS Melodic](http://wiki.ros.org/melodic/Installation/Ubuntu)
- Setup your sources.list
- Set up your keys
```
sudo apt update
sudo apt install ros-melodic-ros-base
```
## Environment setup
- Add to bashrc

```
# Set ROS Melodic
source /opt/ros/melodic/setup.bash
source ~/catkin_ws/devel/setup.bash

# Set ROS Network
# export ROS_HOSTNAME=xxx.xxx.xxx.xxx
# export ROS_MASTER_URI=http://${ROS_HOSTNAME}:11311

# Set ROS alias command
alias cw='cd ~/catkin_ws'
alias cs='cd ~/catkin_ws/src'
alias cm='cd ~/catkin_ws && catkin_make'
```
- Update
```
source ~/.bashrc
```
## Dependencies

- for jetson-inference
```
sudo apt-get install ros-melodic-image-transport
sudo apt-get install ros-melodic-image-publisher
sudo apt-get install ros-melodic-vision-msgs
```
- Initialize rosdep
```
sudo rosdep init
rosdep update
```
## Workspace
```
mkdir -p ~/catkin_ws/src
cd ~/catkin_ws/
catkin_make
```
## Test
```
roscore
```
# Links
- [Jetson Nano – Headless Setup](https://www.jetsonhacks.com/2019/08/21/jetson-nano-headless-setup/)
- [Install ROS on Jetson Nano](https://www.jetsonhacks.com/2019/10/23/install-ros-on-jetson-nano/)
- https://github.com/dusty-nv/ros_deep_learning
- [Введение в ROS](http://docs.voltbro.ru/starting-ros/)
# Installation
## Ubuntu
- [Write Image to the microSD Card](https://developer.nvidia.com/embedded/learn/get-started-jetson-nano-devkit#write)
- You will need to supply power to the Jetson through the barrel jack (don’t forget the jumper on J48!). Connect the micro-USB connector to the Jetson, and the other end of the USB cable to the host PC.
- [Headless Mode Flow in oem-config](https://docs.nvidia.com/jetson/l4t/index.html#page/Tegra%2520Linux%2520Driver%2520Package%2520Development%2520Guide%2Fflashing.html%23wwpID0E0WB0HA)
```
sudo apt install screen
sudo screen /dev/ttyACM0 115200
```
- NVIDIA does not recommend choosing the wireless network interface at this time ⚠️ 
- Select **Ethernet** as the primary network interface. Let's say Jetson IP is 192.168.1.44. 
```
sudo update
sudo upgrade
sudo shutdown -r 0 # and wait ~45 seconds 
ssh avk@192.168.1.44
```
- [Configure WiFi Connections](https://docs.ubuntu.com/core/en/stacks/network/network-manager/docs/configure-wifi-connections)

## Useful tips
- [JetsonNano - Useful tips before using Nano](https://spyjetson.blogspot.com/2019/09/jetson-nano-useful-tips-before-you.html)
```
$ cat /etc/nv_tegra_release 
# R32 (release), REVISION: 4.3, GCID: 21589087, BOARD: t210ref, EABI: aarch64, DATE: ...
```
### Increase swap memory
```
git clone https://github.com/JetsonHacksNano/installSwapfile
cd installSwapfile
./installSwapfile.sh
...
Setting up swapspace version 1, size = 6 GiB
...
Reboot to make sure changes are in effect
```
### Install tools
```
sudo apt install mc nano meld geany retext
```
- [Monitoring Jetson Series](https://spyjetson.blogspot.com/2019/11/monitoring-jetson-series.html)
```
sudo apt install python-pip
su -
pip install -U jetson-stats
jtop
```
Run this tool to maximize the Jetson Nano performance:
```
sudo jetson_clocks
```
### Remove LibreOffice
- [Remove all deb installation packages](https://elinux.org/Jetson/FAQ/BSP/RootFS_Reduction)
```
sudo apt purge thunderbird libreoffice*
sudo apt clean
sudo apt autoremove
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
sudo apt install ros-melodic-image-transport
sudo apt install ros-melodic-image-publisher
sudo apt install ros-melodic-vision-msgs
```
- Initialize rosdep
```
sudo apt install python-rosdep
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
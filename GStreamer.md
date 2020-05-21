# Camera
## Logitech C920
- Simple test
```
sudo apt install v4l-utils
v4l2-ctl --list-devices
v4l2-ctl -d /dev/video0 -c power_line_frequency=1
gst-launch-1.0 -e v4l2src device='/dev/video0' ! \
    'video/x-raw, width=1280, height=720' ! xvimagesink
```
## CSI
- [Video Streaming](https://docs.nvidia.com/jetson/l4t/index.html#page/Tegra%2520Linux%2520Driver%2520Package%2520Development%2520Guide%2Faccelerated_gstreamer.html%23wwpID0E0GN0HA)
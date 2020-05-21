# Camera
## Logitech C920
- Simple test
```
# sudo apt install v4l-utils
# v4l2-ctl --list-devices
# v4l2-ctl -d /dev/video0 -c power_line_frequency=1
# gst-launch-1.0 -e v4l2src device='/dev/video0' ! 'video/x-raw, width=1280, height=720' ! xvimagesink
```
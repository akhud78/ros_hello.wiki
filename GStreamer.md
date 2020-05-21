# Camera
## Logitech C920
- Install **v4l-utils** video4linux command line utilities .
- Set power line frequency to 50 Hz (default 60 Hz).
- Run simple video test.
```
sudo apt install v4l-utils
v4l2-ctl --list-devices
v4l2-ctl -d /dev/video0 -c power_line_frequency=1
gst-launch-1.0 -e v4l2src device='/dev/video0' ! \
    'video/x-raw, width=1280, height=720' ! xvimagesink
```
## CSI-Camera 
### Video Streaming from Jetson to Host
- Let's say Jetson IP is 192.168.1.44. Run on Jetson **gst-launch**.   
- Send video to host=192.168.1.50 port=1234 
```
ssh avk@192.168.1.44
gst-launch-1.0 nvarguscamerasrc ! \
    'video/x-raw(memory:NVMM), format=NV12, width=1280, height=720' ! \
    nvv4l2h264enc insert-sps-pps=true ! h264parse ! rtph264pay pt=96 ! \
    udpsink host=192.168.1.50 port=1234 sync=false -e
```
- Run on Host
```
gst-launch-1.0 -v udpsrc port=1234 ! \
    'application/x-rtp, media=video, clock-rate=90000, encoding-name=H264' ! \
    rtph264depay ! h264parse ! decodebin ! videoconvert ! xvimagesink sync=false
```
# Links
- https://github.com/JetsonHacksNano/CSI-Camera
- [Video Streaming with GStreamer-1.0](https://docs.nvidia.com/jetson/l4t/index.html#page/Tegra%2520Linux%2520Driver%2520Package%2520Development%2520Guide%2Faccelerated_gstreamer.html%23wwpID0E0GN0HA)
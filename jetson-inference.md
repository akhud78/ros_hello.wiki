# Building the Project from Source
## Quick Reference
```
$ sudo apt-get update
$ sudo apt-get install git cmake libpython3-dev python3-numpy
$ git clone https://github.com/dusty-nv/jetson-inference # add -b 20200514 for old version
$ cd jetson-inference
$ git submodule update --init
$ mkdir build
$ cd build
$ cmake ../
$ make -j$(nproc)
$ sudo make install
$ sudo ldconfig
```
## Maximize jetson performance
```
$ sudo jetson_clocks --fan # set PWM fan speed to maximal
```
## Update before build
- Save local changes while pulling (CMakeLists.txt)
```
$ cd jetson-inference
$ git status
$ git add .
$ git stash
$ git pull
$ git submodule update --init --recursive
$ git stash pop
```
## Change CMakeLists.txt for `x86_64`
```
        -gencode arch=compute_53,code=sm_53
+        -gencode arch=compute_61,code=sm_61
        -gencode arch=compute_62,code=sm_62
...
 include_directories(${PROJECT_INCLUDE_DIR} ${PROJECT_INCLUDE_DIR}/jetson-inference ${PROJECT_INCLUDE_DIR}/jetson-utils)
-include_directories(/usr/include/gstreamer-1.0 /usr/lib/aarch64-linux-gnu/gstreamer-1.0/include ...
+
+include_directories(/usr/include/gstreamer-1.0 /usr/include/glib-2.0 /usr/include/libxml2)
+if (CMAKE_SYSTEM_PROCESSOR MATCHES "x86_64.*")
+    include_directories(/usr/lib/x86_64-linux-gnu/gstreamer-1.0/include /usr/lib/x86_64-linux-gnu/glib-2.0/include/)   
+else ()
+    include_directories(/usr/lib/aarch64-linux-gnu/gstreamer-1.0/include  /usr/lib/aarch64-linux-gnu/glib-2.0/include/)
+endif ()
```
# Examples
- [Coding Your Own Image Recognition Program (C++)](https://github.com/dusty-nv/jetson-inference/blob/master/docs/imagenet-example-2.md)
```
$ cd ~
$ cd jetson-inference/examples/my-recognition
$ mkdir build && cd build
$ cmake ..
$ make
$ ./my-recognition ../polar_bear.jpg
...
class 0296 - 0.999999  (ice bear, polar bear, Ursus Maritimus, Thalarctos maritimus)
```
# Links
- https://github.com/dusty-nv/jetson-inference
- https://github.com/dusty-nv/ros_deep_learning
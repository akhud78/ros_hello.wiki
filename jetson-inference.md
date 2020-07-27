# Building the Project from Source
## Quick Reference
```
$ sudo apt-get update
$ sudo apt-get install git cmake libpython3-dev python3-numpy
$ git clone --recursive https://github.com/dusty-nv/jetson-inference
$ cd jetson-inference
$ mkdir build
$ cd build
$ cmake ../
$ make -j$(nproc)
$ sudo make install
$ sudo ldconfig
```
## Update before build
```
$ cd jetson-inference
$ git status
$ git add .
$ git stash
$ git pull
$ git submodule update --init --recursive
$ git stash pop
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
- [Unable to install nvidia drivers on Ubuntu 18.04](https://askubuntu.com/questions/1077493/unable-to-install-nvidia-drivers-on-ubuntu-18-04)
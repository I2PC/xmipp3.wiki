# Installing Xmipp on Centos 7

## Required dependencies
**Compiler**
```
sudo yum install openmpi-devel 
export PATH=$PATH:[path_get_typing_"which mpicc"]

yum install centos-release-scl
yum install devtoolset-8-gcc devtoolset-8-gcc-c++
scl enable devtoolset-8 -- bash

ln -s  ["which gcc"]  /usr/bin/gcc
ln -s  ["which g++"]  /usr/bin/g++

```
**Other dependencies**

`sudo apt install -y scons libfftw3-dev libopenmpi-dev libhdf5-dev python3-numpy python3-dev libtiff5-dev libsqlite3-dev default-jdk git cmake python3-devel python3-tkinter wget fftw-devel  libjpeg-devel java-1.8.0-openjdk-devel`


## Optional dependencies
**CUDA**
Follow official [install instructions](https://developer.nvidia.com/cuda-toolkit-archive)  

**OpenCV**
`sudo yum install opencv-devel`

## Installation
`git clone https://github.com/I2PC/xmipp.git && cd xmipp && ./xmipp`
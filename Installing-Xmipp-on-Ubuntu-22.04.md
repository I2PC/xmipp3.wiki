# Installing Xmipp on Ubuntu 22.04

## Required dependencies
**Compiler (when using CUDA 10.2)**
```
sudo apt install gcc-8 g++-8
sudo update-alternatives --remove-all gcc
sudo update-alternatives --remove-all g++
sudo update-alternatives --install /usr/bin/g++ g++ /usr/bin/g++-8 50
sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-8 50
```

**Compiler (for CUDA 11.2 or without CUDA)**

```
sudo apt install gcc-10 g++-10
sudo update-alternatives --install /usr/bin/g++ g++ /usr/bin/g++-10 50
sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-10 50
```
**GCC version compatible-11**

GCC-11 has some problems in the installation; if appear: _undefined reference to `std::..._ Please follow those instructions: https://github.com/I2PC/xmipp/issues/583 or use gcc-10 or older


**Other dependencies**

`sudo apt install -y scons libfftw3-dev libopenmpi-dev libhdf5-dev python3-numpy python3-dev libtiff5-dev libsqlite3-dev default-jdk git cmake`

`pip install scons numpy`

## Optional dependencies
**CUDA**
Follow official [install instructions](https://developer.nvidia.com/cuda-toolkit-archive).
We recommend you to follow the guide for installation of CUDA 11.4 (deb (local))

**OpenCV**
OpenCV is currently not properly supported. See https://github.com/I2PC/xmipp/issues/436 for details.

## Installation
`git clone https://github.com/I2PC/xmipp.git && cd xmipp && ./xmipp`

# Installing Xmipp on Centos 7

## Required dependencies
**Compiler**
```
sudo yum install openmpi-devel 
export PATH=$PATH:["which mpicc"]

yum install centos-release-scl
yum install devtoolset-8-gcc devtoolset-8-gcc-c++
scl enable devtoolset-8 -- bash
```
Find the directory where devtoolset-8-gcc and devtoolset-8-g++ was installed. Probably on `/opt/rh/devtoolset-8/root/usr/bin/gcc` and `/opt/rh/devtoolset-8/root/usr/bin/g++`

```
which -a gcc
which -a g++ 
```
Create the symbolic link to devtoolset-8-gXX 
```
ln -s  [`which -a gcc | head -n 1`]  /usr/bin/gcc
ln -s  [`which -a g++ | head -n 1`]  /usr/bin/g++
```

**Other dependencies**

`sudo yum install -y scons libfftw3-dev libopenmpi-dev libhdf5-dev python3-numpy python3-dev libtiff5-dev libsqlite3-dev default-jdk git cmake python3-devel python3-tkinter wget fftw-devel  libjpeg-devel java-1.8.0-openjdk-devel`


## Optional dependencies
**CUDA**
Follow official [install instructions](https://developer.nvidia.com/cuda-toolkit-archive)  

**OpenCV**
`sudo yum install opencv-devel`

## Installation
`git clone https://github.com/I2PC/xmipp.git && cd xmipp && ./xmipp`
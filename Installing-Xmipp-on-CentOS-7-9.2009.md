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
ln -s $(which -a gcc | head -n 1)  /usr/bin/gcc
ln -s $(which -a g++ | head -n 1)  /usr/bin/g++
```

**Other dependencies**

`sudo yum install scons fftw-dev libopenmpi-devel hdf5-devel  libtiff-devel sqlite3-devel default-jdk git cmake python3-devel python3-tkinter wget libjpeg-devel java-1.8.0-openjdk-devel python3-numpy`


## Optional dependencies
**CUDA**
Follow official [install instructions](https://developer.nvidia.com/cuda-toolkit-archive)  

**OpenCV**
`sudo yum install opencv-devel`

## Installation
`git clone https://github.com/I2PC/xmipp.git && cd xmipp && ./xmipp`

## Virtual Machine requirements
Assign two processors to the virtual machine
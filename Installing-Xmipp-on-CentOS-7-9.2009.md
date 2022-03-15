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

**hdf5**

We recommend removing all hdf5 versions and install just `sudo yum install hdf5-devel`
After installation of hdf5-devel, if Xmipp is not able to find it running ./xmipp, please verify that libhdf5* is in `/usr/lib64`, also verify that hdf5.h is in `/usr/include`. If true, please add those paths to the [xmipp.config](https://github.com/I2PC/xmipp/wiki/Xmipp-configuration-(version-20.07)) file as:

`LIBDIRFLAGS= ... -L/usr/lib64`

`INCDIRFLAGS= ... -I/usr/include`

**Other dependencies**

`sudo yum install scons fftw-dev libopenmpi-devel libtiff-devel sqlite3-devel default-jdk git cmake python3-devel python3-tkinter wget libjpeg-devel java-1.8.0-openjdk-devel python3-numpy`


## Optional dependencies
**CUDA**
Follow official [install instructions](https://developer.nvidia.com/cuda-toolkit-archive)  

**OpenCV**
`sudo yum install opencv-devel`

## Installation
`git clone https://github.com/I2PC/xmipp.git && cd xmipp && ./xmipp`

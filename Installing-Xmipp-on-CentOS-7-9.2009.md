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

**hdf5 troubleshooting**

We recommend removing all hdf5 versions and install just hdf5-devel. To do that: 
```
sudo yum remove hdf5
sudo yum remove hdf5-devel
pip uninstall h5py
```
remove all files related to hdf5 in:
* `_/usr/lib64/libhdf5*_`
*  `_/usr/include/hdf5*_ `
*  `_/usr/lib/x86_64-linux-gnu/hdf5_*`
*  `_.../anaconda3/include/H5*.h_ `
*  `_.../anaconda3/include/hdf5*.h_ `
*  `_.../anaconda3/lib/libhdf5*_ `
*  `_.../anaconda3/envs/.../libhdf5*_`

be sure about the gcc version (gcc --version) install hdf5-devel
`sudo yum install hdf5-devel`

**Other dependencies**

`sudo yum install scons fftw-dev libopenmpi-devel libtiff-devel sqlite3-devel default-jdk git cmake python3 python3-devel python3-numpy python3-tkinter wget libjpeg-devel java-1.8.0-openjdk-devel libsq3-devel libzstd`


## Optional dependencies
**CUDA**
Follow official [install instructions](https://developer.nvidia.com/cuda-toolkit-archive)  

**OpenCV**
`sudo yum install opencv-devel`

## Installation
`git clone https://github.com/I2PC/xmipp.git && cd xmipp && ./xmipp`

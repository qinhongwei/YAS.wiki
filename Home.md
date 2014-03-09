Home | [Documentation](Documentation.md) | [Tutorials](Tutorials.md)

# Quickstart


[![YAS](http://img.youtube.com/vi/T1rRg-LkLio/0.jpg)](http://www.youtube.com/watch?v=T1rRg-LkLio)


## Theory

Details on the underlying theory can be found in

> J. Balzer, M. Peters, S. Soatto: Volumetric Reconstruction Applied to Perceptual Studies of Size and Weight, IEEE WACV, 2014.

A preprint is available [here](http://arxiv.org/abs/1311.2642
). Please cite if you use the software in your own published work. 

## Contributors
- [J. Balzer](https://sites.google.com/site/jonabalzer/)
- [T. Mörwald](http://users.acin.tuwien.ac.at/tmoerwald/)

## Dependencies
- [OpenNI](http://www.openni.org/OpenNI)
- [OpenCV](http://opencv.org/)
- [QT](http://qt-project.org/)
- [OpenEXR](http://www.openexr.com/)
- [libANN](http://www.cs.umd.edu/~mount/ANN/)
- [Boost](http://www.boost.org/)
- [OpenMP](http://openmp.org/wp/) (optional)

## Build instructions 

### Installing the driver

Unless you have upgraded your Ubuntu to version 13.04 or 13.10, you should be fine with the precompiled binaries which can be download from the [Primesense website](http://www.openni.org/openni-sdk/). Simply unzip the driver and call the install script, while the sensor is not connected to your machine. Once the driver is installed, a good test to verify whether it is working properly is to plug in your device and run the `SimpleViewer` located in the subfolder `/Samples/Bin`.

Otherwise, you will need to download the sources from [GitHub](https://github.com/OpenNI/OpenNI2). Inside the make file `ThirdParty/PSCommon/BuildSystem/CommonCppMakefile` add `pthread` to the variable `$USED_LIBS` in line 29. From inside the root directory call 
```
sudo make
```
Create a folder 
```
mkdir Redist
```
and copy the contents of `/Bin/x64-Release` to it. Run 
```
sudo ./install.sh
```

### Building YAS

Clone the repository, e.g., by typing
```
git clone https://bitbucket.org/jbalzer/yas.git
```
This will automatically create a subfolder `yas`. Change into this directory
```
cd yas
```
and create a directory for the out-of-core build, say
```
mkdir build
```
Call qmake from the build directory specifying the location of the driver package (which you extracted previously from the archive in `/Packaging/Final`), e.g.,
```
cd build
qmake .. "OPENNI_DIR=/home/jbalzer/Workspace/OpenNI"
```
Start the build process by
```
make
```
**Important**: Any attempts to install the driver binaries in a system path failed so far (please, contact me if you are more successful). Consequently, you have to copy the contents of `$OPENNI_DIR/Redist` to the folder that contains the YAS executable, e.g., from within the build directory type
```
cp -ra /home/jbalzer/Workspace/OpenNI/Redist/. . 
```
Start YAS
```
./yas
```
and enjoy!

### A note for Mac users

The build process on Max is slightly more involved, the reason being that OpenEXR relies on POSIX semaphores for thread synchronization. MacOS is not 100% POSIX compliant as it does not support semaphores. Any attempt to link against OpenEXR binaries included as part of OpenCV or obtained e.g. through MacPorts will cause a runtime error on EXR export. If you are working on MacOS you will have to build the OpenEXR library from source with semaphore support deactivated.
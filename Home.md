Home | [Documentation](Documentation.md) | [Tutorials](Tutorials.md)

# Quickstart

## Theory

Details on the underlying theory can be found in

> J. Balzer, M. Peters, S. Soatto: Volumetric Reconstruction Applied to Perceptual Studies of Size and Weight IEEE WACV, 2014.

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

Download the latest OpenNI driver. Inside `/Source/Tools/NiViewer/Makefile` add `LDFLAGS += -L/lib/x86_64-linux-gnu/ -lrt` to line 26. Inside `/ThirdParty/PSCommon/BuildSystem/CommonCppMakefile` add `-lpthread` before `-Wl,-rpath ./` in line 97. Type
```
make
```
Root privileges may be requires. Change to the directory ```/Packaging``` and execute
```
./ReleaseVersion.py x64
```
Under the directory `/Final`, you will find the driver package. Unzip it and run the install script
```
sudo ./install.sh
```
Make sure that all other dependencies are installed in default locations. 

### Building YAS

Clone the repository, e.g., by typing
```
git clone git@bitbucket.org:jbalzer/yas.git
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

The build process on Max is slightly more involved, the reason being that OpenEXR relies on POSIX semaphores for thread synchronization. MacOS is not 100% POSIX compliant as it does not support semaphores. Any attempt to link against OpenEXR binaries included as part of OpenCV or obtained e.g. through MacPorts will cause a runtime error on EXR export.
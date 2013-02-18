# KinectScan

## Installation

Install the following:

- [QT](http://qt-project.org/)
- [OpenCV](http://opencv.willowgarage.com/wiki/)
- [OpenEXR](http://www.openexr.com)

Change to the source code directory and type

```
$ qmake
```
followed by

```
$ make
```
If there are problems with compilation/linkage open the qmake file and check whether it points to the locations of OpenCV and OpenEXR.

For live capture, a Kinect must be connected to your computer, and its device drivers properly installed. A description how to install the driver can be found [here](http://igorbarbosa.com/articles/how-to-install-kin-in-linux-mint-12-ubuntu/).

## Basic Usage

![User Interface](./interface.jpg)

### Live capture


### Post-processing

<object width="560" height="315"><param name="movie" value="http://www.youtube.com/v/DXTvbHCG2zI?hl=en_US&amp;version=3"></param><param name="allowFullScreen" value="true"></param><param name="allowscriptaccess" value="always"></param><embed src="http://www.youtube.com/v/DXTvbHCG2zI?hl=en_US&amp;version=3" type="application/x-shockwave-flash" width="560" height="315" allowscriptaccess="always" allowfullscreen="true"></embed></object>

## Theory


Alignment utilizes a random sampling and consesus procedure. First, tentative matches are computed based on SIFT matches:

![Matches](./matches.png)

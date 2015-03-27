Welcome to the OculusMeetsAR wiki!

#Hardware Requirements
This is the hardware we are developing for:
##Cameras
2x [Logitech C310](http://www.logitech.com/de-de/product/hd-webcam-c310)

[3D-Printed camera mounts and lens mounts](https://github.com/ands/OculusMeetsAR/tree/master/Hardware/Printmodels)
##Head-Mounted Display
[Oculus Rift DK2](https://www.oculus.com/dk2/)
##Tracking
[OptiTrack Flex 3](http://www.optitrack.com/products/flex-3/)

#Calibration
Our tool for stereo calibration is located in the [hardware folder](https://github.com/ands/OculusMeetsAR/tree/master/Hardware). Click [here](https://github.com/ands/OculusMeetsAR/wiki/Calibration) for a step-by-step guide.

#ARLib
This is the main thing we are developing here:
##[ARLibVideo](https://github.com/ands/OculusMeetsAR/wiki/Video-Module)
The library that grabs real-time images from the cameras attached to the Oculus Rift DK2.
##[ARLibOculus](https://github.com/ands/OculusMeetsAR/wiki/Oculus-Module)
A small wrapper for LibOVR. Only the needed parts.
##[ARLibTracking](https://github.com/ands/OculusMeetsAR/wiki/Tracking-Module)
An rigid body tracking input library on top of the NatNetSDK.
##[ARLibOgre](https://github.com/ands/OculusMeetsAR/wiki/Ogre-Module)
The library that makes it easy to use ARLib in OGRE v1.9.
This is the only part of ARLib that depends on OGRE!
##[ARLibSound](https://github.com/ands/OculusMeetsAR/wiki/Sound-Module)
TODO

#ARLib_Samples
These are simple example projects that show how to use ARLib with OGRE.
##[SimpleScene](https://github.com/ands/OculusMeetsAR/wiki/SimpleScene)
A simple example scene with some static objects placed around you.
##[RemoteGame](https://github.com/ands/OculusMeetsAR/wiki/RemoteGame)
A simple game where one has to defend against the laser bullets of a Star Wars Remote.
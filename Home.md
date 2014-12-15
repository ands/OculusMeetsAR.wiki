Welcome to the OculusMeetsAR wiki!

#Hardware Requirements
This is the hardware we are developing for:
##Cameras
2x Logitech C310
3D-Printed camera mounts.
##Head-Mounted Display
Oculus Rift DK2
##Tracking
OptiTrack Flex ??

#ARLib
This is the main thing we are developing here:
##ARLibVision
The library that grabs real-time images from the cameras attached to the Oculus Rift DK2.
##[ARLibOculus](https://github.com/ands/OculusMeetsAR/wiki/Oculus-Module)
A small object-oriented wrapper for LibOVR. Only the needed parts.
##[ARLibTracking](https://github.com/ands/OculusMeetsAR/wiki/Tracking-Module)
An object-oriented rigid body tracking input library on top of the NatNetSDK.
##[ARLibOgre](https://github.com/ands/OculusMeetsAR/wiki/Ogre-Module)
The library that makes it easy to use ARLib in OGRE v1.9.
This should be the only library part of ARLib that depends on OGRE!

#ARLib_Samples
These are some example projects that show off our framework.
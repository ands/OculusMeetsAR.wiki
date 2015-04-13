Welcome to the OculusMeetsAR wiki!

#Hardware Requirements
Please note that every single part of the following hardware configuration is optional in the example applications.
You do not need any of the hardware present to develop with ARLib!
The hardware we were developing for:
- 2x [Logitech C310 Webcams](http://www.logitech.com/de-de/product/hd-webcam-c310)
- [3D-Printed camera mounts and lens mounts](https://github.com/ands/OculusMeetsAR/tree/master/Hardware/Printmodels)
- 2x [Fisheye 1.8mm lens F2.0](http://www.camera2000.com/en/cctv-board-security-video-camera-1-8mm-lens-f2-0.html)
- [Oculus Rift DK2 Head-Mounted Display](https://www.oculus.com/dk2/)
- [OptiTrack Flex 3 Tracking System](http://www.optitrack.com/products/flex-3/)

Here is an exploded-view drawing of our modified HMD:
![](https://raw.githubusercontent.com/wiki/ands/OculusMeetsAR/images/explosion.jpg)
The components from left to right: Oculus Rift DK2, 3D-printed camera mount, Logitech C310s, 3D-printed lens mounts, lenses.

##Lens selection and camera calibration
Regarding our hardware choices we recommend William Steptoe's [documentation on his project AR-Rift](http://willsteptoe.com/post/67399683294/ar-rift-camera-selection-part-2). According to different user-reports, the actual horizontal FOV of the DK2, which should be matched by the lenses, is only about 80°-90°. With our lenses, we got a vertical* FOV of approximately 75°, so for a more accurate matching one might want to buy lenses with a smaller focal length. To prevent easy mistakes on your search for other lenses, we recommend [this post by Brandon Pomeroy](http://pomeroyprinting.blogspot.de/2014/04/modifying-logitech-c310-hd-webcam.html).

*Remark: This is the relevant FOV since the cameras are mounted with a 90° rotation!

For calibration we used Davide Scaramuzzas [OCamCalib toolbox](https://sites.google.com/site/scarabotix/ocamcalib-toolbox) along with a small [stereo calibration tool](https://github.com/ands/OculusMeetsAR/tree/master/Hardware), we implemented using OpenCV. Click [here](https://github.com/ands/OculusMeetsAR/wiki/Calibration) for a step-by-step guide and technical details.

#ARLib
This is the main library we are developing here. It is comprised of the following modules:

- [ARLibVideo](https://github.com/ands/OculusMeetsAR/wiki/Video-Module):
The stereo video input library.
It grabs real-time video streams from the two cameras attached to the Oculus Rift DK2
and provides coordinate lookup tables to undistort them according to their lens parameters and
align them to one another according to their precalculated homographies.

- [ARLibOculus](https://github.com/ands/OculusMeetsAR/wiki/Oculus-Module):
A small wrapper for LibOVR.
Only the needed parts.
It initializes the HMD, provides the LibOVR configuration parameters and the latest LibOVR tracking data.

- [ARLibTracking](https://github.com/ands/OculusMeetsAR/wiki/Tracking-Module):
The rigid body tracking library.
It uses the NatNetSDK and/or ARLibOculus to provide the latest positions and orientations of rigid bodies as well as a fraction of their tracking history for retroactive queries.

- [ARLibOgre](https://github.com/ands/OculusMeetsAR/wiki/Ogre-Module):
The OGRE 1.9 interface library.
The only part of ARLib that depends on OGRE!
Provides all the shaders, materials, render targets and abstracted components that can be directly inserted into a scene.

[//]: # (##[ARLibSound](https://github.com/ands/OculusMeetsAR/wiki/Sound-Module))
[//]: # (TODO?)

#ARLib_Samples
We provide two simple example projects that demonstrate the usage of ARLib within OGRE:

- [SimpleScene](https://github.com/ands/OculusMeetsAR/wiki/SimpleScene):
A simple example scene with some static objects placed around the origin.

- [RemoteGame](https://github.com/ands/OculusMeetsAR/wiki/RemoteGame):
A simple game where one has to defend against laser bullets of a Star Wars Remote.
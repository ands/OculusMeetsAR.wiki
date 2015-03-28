<p align="center">
  <a href="https://www.youtube.com/watch?v=xoWWfk32TR4&index=3&list=PLhHrY3VnlsyW8hXCeFxSEMeTvPfaKLa_S">
    <img src="https://raw.githubusercontent.com/wiki/ands/OculusMeetsAR/images/SimpleSceneThumb.png" alt="OculusMeetsAR - SimpleScene"/>
  </a>
</p>

This is the basic example.
It shows the initialization and usage of ARLib for a simple Augmented Reality task in OGRE.
This example can also be used to test the hardware setup.
Please note that none of the hardware components have to be connected to start this example.
It will tell you in the console/logfile if there were any detected problems.
To keep the example simple, only three static cubes are added to the Scene.
Using the tracking system, you should be able to look and walk around them and see how stable their appearance is.
Using the keybindings below, you may want to finetune the video positions and sizes as well as their constant hardware latency for a smooth experience.

#Keybindings
- **'C'**: Set the origin of the scene to the current position and orientation of the Oculus Rift.
- **'N'**: Toggle the [Non-Photorealistic Rendering watercolor postprocessing effect](https://github.com/ands/OculusMeetsAR/wiki/Postprocessing) on/off.
- **'9'**: Increase the amount of constant video latency (for the retroactive positioning of video frames in the scene).
- **'0'**: Decrease the amount of constant video latency (for the retroactive positioning of video frames in the scene).
- **'Q'**: Increase the interpupillary distance in the video background.
- **'E'**: Decrease the interpupillary distance in the video background.
- **'CTRL'**: Eye selection. The left eye is selected by default. While the key is pressed, the right eye is selected.
- **'D'**: Move the video placement for the selected eye to the right.
- **'A'**: Move the video placement for the selected eye to the left.
- **'W'**: Move the video placement for the selected eye up.
- **'S'**: Move the video placement for the selected eye down.
- **RIGHT**: Increase the size of the selected eye horizontally.
- **LEFT**: Decrease the size of the selected eye horizontally.
- **UP**: Increase the size of the selected eye vertically.
- **DOWN**: Decrease the size of the selected eye vertically.
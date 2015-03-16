0. Before starting the stereo calibration, download the [OCamCalib Toolbox](https://sites.google.com/site/scarabotix/ocamcalib-toolbox) for Matlab provided by Davide Scaramuzza. Use this tool to calculate the intrinsic camera parameters for both cameras. We recommend our calibration tool to take snapshots for both cameras (see 2.). Rename the two resulting calib_results.txt to calib_results_CAM1.txt (left camera) and calib_results_CAM2.txt (right camera) and place these files at /Hardware/Calibration_Tool/media/

1. Connect your webcams to the system and start our [calibration tool](https://github.com/ands/OculusMeetsAR/tree/master/Hardware/Calibration_Tool). You will see the main menu.


Note: We built our system for two Logitech C310 webcams with Logitech drivers installed. If you don't want to use Logitech Cxxx cameras or the Logitech drivers, you will have to modify the [VideoPlayer.cpp](https://github.com/ands/OculusMeetsAR/tree/master/ARLib/src/Video).
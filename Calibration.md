1. Before starting the stereo calibration, download the [OCamCalib Toolbox](https://sites.google.com/site/scarabotix/ocamcalib-toolbox) for Matlab provided by Davide Scaramuzza. Use this tool to calculate the intrinsic camera parameters for both cameras. We recommend our calibration tool to take snapshots for both cameras (see 3). Rename the two resulting calib_results.txt to calib_results_CAM1.txt (left camera) and calib_results_CAM2.txt (right camera) and place these files at /Hardware/Calibration_Tool/media/

2. Connect your webcams to the system and start our [calibration tool](https://github.com/ands/OculusMeetsAR/tree/master/Hardware/Calibration_Tool). You will see the main menu.
![](https://raw.githubusercontent.com/wiki/ands/OculusMeetsAR/images/0%20-%20main.jpg)
Note: We built our system for two Logitech C310 webcams with Logitech drivers installed. If you don't want to use Logitech Cxxx cameras or the Logitech drivers, you will have to modify the [VideoPlayer.cpp](https://github.com/ands/OculusMeetsAR/tree/master/ARLib/src/Video).

3. Take snapshots, which you can use for the stereo calibration (main menu option 1). After selecting this option, press SPACE to take snapshot or ESC to exit.

4. Load the images from the media folder (main menu option 2). The tool will list the snapshots.
![](https://raw.githubusercontent.com/wiki/ands/OculusMeetsAR/images/2%20-%20imageloader.jpg)
Now select the snapshots, you want to use for calibration (simply press ENTER to select all). Here we decided to choose the snapshot pairs 1,2,3,4 and 7. Then our tool loads and undistorts (according to the previously determined ocam models) the images.
![](https://raw.githubusercontent.com/wiki/ands/OculusMeetsAR/images/3%20-%20imageloader.jpg)

5. Extract and match keypoints (main menu option 3).
![](https://raw.githubusercontent.com/wiki/ands/OculusMeetsAR/images/4%20-%20keypoints.jpg)
Select the second option and choose the method for keypoint extraction and matching - [SIFT](http://en.wikipedia.org/wiki/Scale-invariant_feature_transform), chessboard detection (using OpenCV's chessboard corner detector), or a combination of both. 
![](https://raw.githubusercontent.com/wiki/ands/OculusMeetsAR/images/5%20-%20keypoints.jpg)
If you choose the first or last method, you will have the option to check the matches manually.
![](https://raw.githubusercontent.com/wiki/ands/OculusMeetsAR/images/6%20-%20keypoints.jpg)
If you want to examine the matches manually, for every match you will get an image like this.
![](https://raw.githubusercontent.com/wiki/ands/OculusMeetsAR/images/7%20-%20keypoints.jpg)
Now press the RIGHT ARROW KEY to accept the currently displayed match or any other key to reject it. After matching the keypoints of an image pair, the console will tell you, how many matches you accepted and how many of those were added to the final collection of matches. Some correct matches might be discarded because of previously added very similar matches.
![](https://raw.githubusercontent.com/wiki/ands/OculusMeetsAR/images/8%20-%20keypoints.jpg)
For chessboard matching you need to enter the number of inner chessboard corners (e.g. for a standard 8x8 chessboard enter 7 as x-size as well as y-size).
![](https://raw.githubusercontent.com/wiki/ands/OculusMeetsAR/images/9%20-%20keypoints.jpg)

6. Approximate the [epipolar geometry](http://en.wikipedia.org/wiki/Epipolar_geometry) (main menu option 4). With the calculated or selected matches we now want to estimate the fundamental matrix as well as the homographies, which we can use to rectify our camera streams.
![](https://raw.githubusercontent.com/wiki/ands/OculusMeetsAR/images/9%20-%20epipolar.jpg)
Here we used two methods: 1. The implementation of Hartley's [8-point-algorithm](http://docs.opencv.org/modules/calib3d/doc/camera_calibration_and_3d_reconstruction.html#findfundamentalmat) from OpenCV, which uses RANSAC for more than 8 points. 2. We implemented [this paper](http://publica.fraunhofer.de/documents/N-246139.html) by Zilly, Müller, Eisert and Kauff.
![](https://raw.githubusercontent.com/wiki/ands/OculusMeetsAR/images/10%20-%20epipolar.jpg)
If you choose the latter, you can calculate the rectifying homographies either according to the mentioned paper or using [OpenCV's implementation of Hartley's algorithm](http://docs.opencv.org/modules/calib3d/doc/camera_calibration_and_3d_reconstruction.html#stereorectifyuncalibrated).
![](https://raw.githubusercontent.com/wiki/ands/OculusMeetsAR/images/11%20-%20epipolar.jpg)

7. Visualize the approximated fundamental matrix and homogrphies (main menu option 5). This will draw some epipolar lines on the first image pair loaded. Furthermore it will rectify theses images. The results are saved to the media folder.
![Epipolar lines](https://raw.githubusercontent.com/wiki/ands/OculusMeetsAR/images/12%20-%20visu.jpg)
![Left rectified](https://raw.githubusercontent.com/wiki/ands/OculusMeetsAR/images/13%20-%20visu.jpg)
![Right rectified](https://raw.githubusercontent.com/wiki/ands/OculusMeetsAR/images/14%20-%20visu.jpg)

8. If you are satisfied with the results, you will have to copy the files homography_CAM1.txt and homography_CAM2.txt from the media folder to ARLibSamples/media/.


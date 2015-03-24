In order to grab the video from the two Logitech C310 webcams we used the capture class from Microsofts Media Foundation example [MFCaptureToFileSample](https://msdn.microsoft.com/en-us/library/windows/desktop/ee663604%28v=vs.85%29.aspx) and modified [it](https://github.com/ands/OculusMeetsAR/blob/master/ARLib/src/Video/CCapture.cpp). If you want to use different cameras, video resolution or drivers, you'll have to modify this class (especially the ConfigureSourceReader function, where we set the video format). Furthermore you'll need to modify the camera selection in the constructor of [VideoPlayer.cpp](https://github.com/ands/OculusMeetsAR/blob/master/ARLib/src/Video/videoplayer.cpp).

However if you just want to use the video module with two C310 and the drivers provided by Logitech, you'll just have to create a VideoPlayer instance via

`VideoPlayer(int cameraNumber = 0,
const char *ocamModelParametersFilename = NULL,
float videoDistance = 4.0f,
const char *homographyMatrixFilename = NULL);`



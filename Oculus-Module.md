ARLibOculus is just a lightweight single-class wrapper for the needed parts of LibOVR (the Oculus SDK).
Including [ARLib/Oculus/Rift.h](https://github.com/ands/OculusMeetsAR/blob/master/ARLib/include/ARLib/Oculus/Rift.h) won't pull any LibOVR header files into your compilation unit.
In fact, it doesn't depend on anything at all!

#[ARLib::Rift](https://github.com/ands/OculusMeetsAR/blob/master/ARLib/include/ARLib/Oculus/Rift.h)

##Static Methods

---

```C++
static void init();
```
Initializes LibOVR. Must be called once before using anything else from ARLibOculus.

---

```C++
static void shutdown();
```
Shuts down LibOVR. Should be called once after deleting all ARLib::Rift instances.

---

```C++
static bool available(int id);
```
Test if an Oculus Rift device with the specified id is connected (0 is the first connected Rift).

---

##Methods

---

```C++
enum RIFT_ERROR_CODE
{
	RIFT_OK,
	RIFT_CONNECTION_ERROR,
	RIFT_TRACKING_ERROR
};

RIFT_ERROR_CODE initialize(int id);
```
Initializes this instance. Tries to connect to the Oculus Rift device with the specified id. Returns RIFT_OK on success.

---

```C++
void getTextureSizes(
	int *size2dL,
	int *size2dR);
```
Writes the recommended render target texture/framebuffer resolutions for each eye into the specified int[2] arrays.

---

```C++
void getUVScalesAndOffsets(
	float *scale2dL, float *offset2dL,
	float *scale2dR, float *offset2dR);
```
Writes texture coordinate shader parameters for each eye to the specified float[2] arrays.
These have to be passed as uniforms to the [ARLibOculusDistortionVertex.glsl](https://github.com/ands/OculusMeetsAR/blob/master/ARLib/ogre_media/ARLibOculusDistortionVertex.glsl) shader.

---

```C++
struct DistortionVertex
{
	float ScreenPosNDC[2]; // [-1,+1],[-1,+1] over the entire framebuffer.
	float TimeWarpFactor;  // Lerp factor between time-warp matrices. Can be encoded in Pos.z.
	float VignetteFactor;  // Vignette fade factor. Can be encoded in Pos.w.
	float TanEyeAnglesR[2];
	float TanEyeAnglesG[2];
	float TanEyeAnglesB[2];
};

void getDistortionGeometries(
	DistortionVertex **verticesL, int *vertexNumL, unsigned short **indicesL, int *indexNumL,
	DistortionVertex **verticesR, int *vertexNumR, unsigned short **indicesR, int *indexNumR);
```
Writes pointers to triangle mesh data and data quantities for the distortion meshes of each eye to the specified locations.

---

```C++
void getProjections(
	float znear, float zfar, bool rightHanded,
	float *aspectRatioL, float *projection4x4L,
	float *aspectRatioR, float *projection4x4R);
```
For specified near and far distances, writes device aspect ratios and projection matrices for each eye into the specified locations.

---

```C++
void getPose(float *position3d, float *orientationQuaternionXYZW);
```
Writes the latest LibOVR tracking position and orientation to the specified float[3] and float[4] arrays.

---

```C++
void recenterPose();
```
Will recenter the tracking position and orientation (yaw component) to the current pose.

---

```C++
float getInterpupillaryDistance();
```
Returns the configured IPD (interpupillary distance) for the current LibOVR user.

---

```C++
bool isPositionCurrentlyTracked();
bool isOrientationCurrentlyTracked();
bool isCameraPoseCurrentlyTracked();
bool isPositionTrackingConnected();
```
Various LibOVR tracking state flags.

---
ARLibOgre contains classes that make it easy to use ARLib in OGRE v1.9.
It is the only part of ARLib that depends on OGRE.
You don't have to use it if you don't want to use OGRE!

---

#Example
Usage in an OGRE scene (have a look at the [ARLib_Samples](https://github.com/ands/OculusMeetsAR/tree/master/ARLib_Samples) for more details):
```C++
// create a rift node and add it to the tracking system
riftNode = new ARLib::RiftSceneNode(rift, sceneManager, 0.001f, 50.0f, 1);
tracker->addRigidBodyEventListener(riftNode);

// add a render target that renders to the rift screen (window)
renderTarget = new ARLib::RiftRenderTarget(rift, root, window);
riftNode->addRenderTarget(renderTarget);

// add a render target that renders to an additional debug output screen (smallWindow)
smallRenderTarget = new ARLib::DebugRenderTarget(smallWindow);
riftNode->addRenderTarget(smallRenderTarget);

// attach video screens (riftVideoScreens->update() needs to be called each frame!)
riftVideoScreens = new ARLib::RiftVideoScreens(sceneManager, riftNode, leftVideoPlayer, rightVideoPlayer, tracker);
```

---

###[ARLib::RiftSceneNode](https://github.com/ands/OculusMeetsAR/blob/master/ARLib/include/ARLib/Ogre/RiftSceneNode.h) : public [ARLib::RiftRigidBodyEventListener](https://github.com/ands/OculusMeetsAR/blob/master/ARLib/include/ARLib/Tracking/RigidBodyEventListener.h#L33)
The RiftSceneNode represents the virtual Oculus Rift device in the OGRE scene.
Especially, it contains the two cameras which represent the eyes.
RenderTargets can be connected to the RiftSceneNode.
```C++
// constructor
RiftSceneNode(ARLib::Rift *rift, Ogre::SceneManager *sceneManager, float zNear, float zFar, unsigned int rigidBodyID);

// the various parts the RiftSceneNode is comprised of
ARLib::Rift *getRift();
Ogre::SceneNode *getBodyNode();
Ogre::SceneNode *getHeadNode();
Ogre::SceneNode *getHeadCalibrationNode();
Ogre::Camera *getLeftCamera();
Ogre::Camera *getRightCamera();

// manually adjustable orientation (useful for mouselook if no actual Oculus Rift device is connected)
void setPitch(Ogre::Radian angle);
void setYaw(Ogre::Radian angle);

// maintain the render targets
void addRenderTarget(ARLib::RenderTarget *renderTarget);
void removeRenderTarget(ARLib::RenderTarget *renderTarget);
void removeAllRenderTargets();
```

###[ARLib::RiftRenderTarget](https://github.com/ands/OculusMeetsAR/blob/master/ARLib/include/ARLib/Ogre/RiftRenderTarget.h) : public [ARLib::RenderTarget](https://github.com/ands/OculusMeetsAR/blob/master/ARLib/include/ARLib/Ogre/RenderTarget.h)
The RiftRenderTarget is the RenderTarget that renders to the Oculus Rift screen (in extended desktop mode), using the provided distortion meshes, vignetting and chromatic aberration correction.
```C++
// constructor
RiftRenderTarget(ARLib::Rift *rift, Ogre::Root *root, Ogre::RenderWindow *renderWindow);
```

###[ARLib::DebugRenderTarget](https://github.com/ands/OculusMeetsAR/blob/master/ARLib/include/ARLib/Ogre/DebugRenderTarget.h) : public [ARLib::RenderTarget](https://github.com/ands/OculusMeetsAR/blob/master/ARLib/include/ARLib/Ogre/RenderTarget.h)
The DebugRenderTarget is a RenderTarget that renders both camera images next to each other directly to a debug output window.
Use this, if you don't have an actual Oculus Rift connected.
```C++
// constructor
DebugRenderTarget(Ogre::RenderWindow *renderWindow);
```

###[ARLib::RiftVideoScreens](https://github.com/ands/OculusMeetsAR/blob/master/ARLib/include/ARLib/Ogre/RiftVideoScreens.h)
RiftVideoScreens manages the streaming and placement of the camera images.
The camera images are placed at the location in the scene where they have been captured (according to their capture timestamp and the Rifts' tracking data history).
```C++
// constructor
RiftVideoScreens(
	Ogre::SceneManager *sceneManager, ARLib::RiftSceneNode *riftNode,
	ARLib::VideoPlayer *videoPlayerLeft, ARLib::VideoPlayer *videoPlayerRight,
	ARLib::TrackingManager *trackingManager = NULL);

// use these to fine-tune the video image positions and sizes
void setOffsets(Ogre::Vector2 leftOffset, Ogre::Vector2 rightOffset);
void setScalings(Ogre::Vector2 leftScale, Ogre::Vector2 rightScale);

// call this every frame to upload the latest camera images
void update();
```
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
```C++
RiftSceneNode(ARLib::Rift *rift, Ogre::SceneManager *sceneManager, float zNear, float zFar, unsigned int rigidBodyID);

ARLib::Rift *getRift();
Ogre::SceneNode *getBodyNode();
Ogre::SceneNode *getHeadNode();
Ogre::SceneNode *getHeadCalibrationNode();
Ogre::Camera *getLeftCamera();
Ogre::Camera *getRightCamera();

void setPitch(Ogre::Radian angle);
void setYaw(Ogre::Radian angle);

void addRenderTarget(ARLib::RenderTarget *renderTarget);
void removeRenderTarget(ARLib::RenderTarget *renderTarget);
void removeAllRenderTargets();
```

###[ARLib::RiftRenderTarget](https://github.com/ands/OculusMeetsAR/blob/master/ARLib/include/ARLib/Ogre/RiftRenderTarget.h) : public [ARLib::RenderTarget](https://github.com/ands/OculusMeetsAR/blob/master/ARLib/include/ARLib/Ogre/RenderTarget.h)
```C++
RiftRenderTarget(ARLib::Rift *rift, Ogre::Root *root, Ogre::RenderWindow *renderWindow);
```

###[ARLib::DebugRenderTarget](https://github.com/ands/OculusMeetsAR/blob/master/ARLib/include/ARLib/Ogre/DebugRenderTarget.h) : public [ARLib::RenderTarget](https://github.com/ands/OculusMeetsAR/blob/master/ARLib/include/ARLib/Ogre/RenderTarget.h)
```C++
DebugRenderTarget(Ogre::RenderWindow *renderWindow);
```

###[ARLib::RiftVideoScreens](https://github.com/ands/OculusMeetsAR/blob/master/ARLib/include/ARLib/Ogre/RiftVideoScreens.h)
```C++
RiftVideoScreens(
	Ogre::SceneManager *sceneManager, ARLib::RiftSceneNode *riftNode,
	ARLib::VideoPlayer *videoPlayerLeft, ARLib::VideoPlayer *videoPlayerRight,
	ARLib::TrackingManager *trackingManager = NULL);

void setOffsets(Ogre::Vector2 leftOffset, Ogre::Vector2 rightOffset);
void setScalings(Ogre::Vector2 leftScale, Ogre::Vector2 rightScale);

void update();
```
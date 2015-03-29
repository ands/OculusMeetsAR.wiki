The Tracking Library supports several methods for real-time pose determination and estimation. Along with the tracking devices included in the Oculus Rift (both DK1 and DK2), any device using the NatNetSDK is supported. The core of this Module is the `TrackingManager` class. It is practically the only necessary interface to fire-up an application with tracking support.

#Initialization of the TrackingManager

Initialization of the tracking manager requires the user to hand over the necessary parameters to the TrackingManager beforehand. First of all we create an instance of the class while also defining its purpose.

    TrackingManager tManager = TrackingManager(ARLib::ARLIB_NATNET | ARLib::ARLIB_RIFT, frameBufferSize, debugOutput);

where frameBufferSize determines the buffer size for retroactive queries (more on that later) and debugOutput is a boolean value enabling debug console output. In this example the tracking manager is set up to connect to a NatNet Server (i.e Motive etc.) as well as reading tracking data from the rifts inertial sensors, providing more stability in the tracking data (there is also support for multiple rifts).

Furthermore the following parameters can (and some have to) be set.

|Function Name|Parameters|Default Values|Description|Necessary for (NatNet,Rift)
|---|---|---|---|---|
|setNatNetConnectionType|   |none|   |(true, false)|
|setNatNetClientIP|string serverIP|localhost|The IP address on which your application runs|(true, false)|
|setNatNetServerIP|string clientIP|localhost|The IP address of the NatNet Server|(true, false)|
|setNatNetHostCommandPort|int port|1510|Network port for commands|(false, false)|
|setNatNetHostDataPort|int port|1511|Network port for streaming data|(false, false)|
|setFrameEvaluationMethod|enum FRAME_EVALUATION_METHOD|FRAME_ROUND|Inter-Frame evaluation method for retroactive queries|(false, false)|

Atfer the setting of the required values, the initialize function of the tracking manager can be called for example in the following way:

    if(ARLib::ARLIB_TRACKING_OK != tManager->initialize()){
        printf("Failed to Initialize Tracking Manager.");
        return -1;
    }

Depending on wether the tracking is critical for your application or not you should exit your program.

#Using the Tracking Manager
The tracking manager needs to be updated on a regular basis (i.e. your event-loop), if your are using the Oculus Rift. For smooth transformations, this should happen at least 75 times per second, that is the frame rate supported by the Oculus DK2, or 60 times per second for the DK1. 

To make objects behave according to the tracking data (i.e. ridig body transformations) they have to inherit from the abstract base class `RigidBodyEventListener`. On each event cycle the manager will notify its listeners of any change in their transformations. A `RigidBodyEventListener` has a, not necessarily unique, ID, which is used to create a correspondence between the rigid bodies on the server (Motive etc.) and the rigid bodies in your application. 

For the Oculus there is a specialized `RigidBodyEventListener` the `RiftRigidBodyEventListener`. The `RiftSceneNode` from the [OgreModule](https://github.com/ands/OculusMeetsAR/wiki/Ogre-Module) is such a specialized listener. On Registration with the Tracking Manager, a handle to the rift is saved and queried for positional data each frame.

#Retroactive Queries

The camera images need to be placed in front of the virtual camera, which is of course a representative of the Oculus. But to reduce the effect of latency, which is naturally imposed by the webcams, the images need to be placed where they were at capture time. This solution works rather nicely in situations where the camera motion is not particularly fast. When the camera is moving faster the user will experience black borders at the edge of the screen, because the images could not cover the whole rendering area. To query the position of the `RiftRigidBodyEventListener` one must call the function.

    RigidBody* TrackingManager::evaluateRigidBody(unsigned int ID, const long long& retroActiveQuery);

ID is of course the RigidBody identifier, and retroActiveQuery is the desired Timestamp formated equavalently to the QueryPerformanceCounter function. 

#Cleaning Up

If the Tracking Manager is no longer used simply delete the handle to it. The cleanup will be taken care of by the destructor. 
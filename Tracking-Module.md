The Tracking Library supports several methods for real-time pose determination and estimation. Along with the tracking devices included in the Oculus Rift (both DK1 and DK2), any device using the NatNetSDK is supported. The core of this Module is the `TrackingManager` class. It is practically the only necessary interface to fire-up an application with tracking support.

#Initialization of the TrackingManager

Initialization of the tracking manager requires the user to hand over the necessary parameters to the TrackingManager beforehand. First of all we create an instance of the class while also defining its purpose.

    TrackingManager tManager = TrackingManager(ARLib::ARLIB_NATNET | ARLib::ARLIB_RIFT, frameBufferSize, debugOutput);

where frameBufferSize determines the buffer size for retroactive querys (more on that later) and debugOutput is a boolean value enabling debug console output. In this example the tracking manager is set up to connect to a NatNet Server (i.e Motive etc.) as well as reading tracking data from the rifts inertial sensors, providing more stability in the tracking data (there is also support for multiple rifts).

Furthermore the following parameters can (and some have to) be set.

|Function Name|Parameters|Default Values|Description|Required for (NatNet,Rift)
|---|---|---|---|---|
|setNatNetConnectionType|   |none|   |(true, false)|
|setNatNetClientIP|string serverIP|localhost|The IP address on which your application runs this is typically the default value|(true, false)|
|setNatNetServerIP|string clientIP|localhost|The IP address of the NatNet Server|(true, false)|

Atfer the setting of the required values, the initialize function of the tracking manager can be called for example in the following way:

    if(ARLib::ARLIB_TRACKING_OK != tManager->initialize()){
        printf("Failed to Initialize Tracking Manager.");
        return -1;
    }

Depending on wether the tracking is critical for your application or not you should exit your program.

#Using the Tracking Manager
The tracking manager needs to be updated on a regular basis (i.e. your event-loop). To make objects behave according to the tracking data (i.e. ridig body transformations) they have to inherit from the abstract base class `RigidBodyEventListener`. On each event cycle the manager will notify its listeners of any change in their transformation- or other parameters. A `RigidBodyEventListener` has a, not necessarily unique, ID, which is used to create a correspondence between the rigid bodies on the server (Motive etc.) and the rigid bodies in your application. 
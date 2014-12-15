The Tracking Library supports several methods for real-time pose determination and estimation. Along with the tracking devices included in the Oculus Rift (both DK1 and DK2), any device using the NatNetSDK is supported. The core of this Module is the TrackingManager class. It is practically the only necessary interface to fire-up a tracking application.

#Initialization of the TrackingManager

Initiaization of the tracking manager requires the user to hand over the necessary parameters to the TrackingManager beforehand. First of all we create an instance of the class while also defining its purpose.
    `TrackingManager tManager = TrackingManager(ARLib::ARLIB_NATNET | ARLib::ARLIB_RIFT, mRift);`
where mRift is an already defined handle to the Oculus Rift Handle defined in ARLibOculus. In this example the tracking manager is set up to connect to a NatNet Server (i.e Motive etc.) as well as reading tracking data from the rifts inertial sensors, providing more stability in the tracking data.


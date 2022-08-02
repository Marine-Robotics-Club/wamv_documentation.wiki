# Overview
Here is a rough overview of how the code on the WAMV platform is structured. The controls are split between high and low level system. Low level consist of operations that have tight timing deadlines and are critical to the WAMV's operation. The high and low level controllers are connected together over the ROS network itself. Both high and low level controllers are connected to microcontrollers to handle sensor interfaces and other serial type communications.

## Low Level
The low level system consists of localization and control. This is segmented from the rest of the system so that if there is a high level task that consumes a significant amount of processing power, the vehicle can still maneuver normally. 
### Localization 
The localization takes the GPS position and converts it to NED local coordinates with odometry data and publishes the [odometry](http://docs.ros.org/en/noetic/api/nav_msgs/html/msg/Odometry.html) message. It does this currently through calculating an imperfect ellipsoid. The odometry consists of the current pose and velocities of the vessel. It should be noted that all orientations are in [quaternions](http://docs.ros.org/en/noetic/api/geometry_msgs/html/msg/Quaternion.html). 
### Controller
This block changes often. We have previously implemented sliding mode, PID, back-stepping etc. Currently the system uses a PID controller to operate the vessel.
### Control Allocation
Currently we have two methods of control allocation. One is utilizing extended thrust representation, and the other is using gradient descent optimization.
### Trajectory Generation
Trajectory generation is currently under development. We are able to navigate by creating arrays of [poses](http://docs.ros.org/en/noetic/api/geometry_msgs/html/msg/Pose.html).
 
  
## High Level
This system is currently under development so more details will go here soon, however it will contain some preliminary information. 
### Autonomy Engine
This is the system that decides what the vessel is going to do and when
### Perception System
#### Detection
This is the process of getting a positive response on some object of some size in our surroundings. This is fed into the trajectory generation most likely as a cost map to enable obstacle avoidance.
#### Classification
Once an object has been detected, it is then sent to the classifier to indicate if this is an object of interest. Positive classifications are then sent to the Autonomy Engine for task related processing.


![WAMV_Software_BD](https://user-images.githubusercontent.com/16947932/182426524-1c82e5cc-d87e-48bc-a2d6-0a593cf45377.png)

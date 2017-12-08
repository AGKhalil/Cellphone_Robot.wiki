This class is the ROS listener node mainly used to listen to information on the ROS network. `Listener` extends [`AbstractNodeMain`](http://docs.ros.org/hydro/api/rosjava_core/html/classorg_1_1ros_1_1node_1_1AbstractNodeMain.html).

This class actually has a publisher of its own. That is done to publish commands to ROS when the ultrasonic sensor alert distance is triggered for avoiding collision.

#### `onStart(final ConnectedNode connectedNode)`
This method is called once an instance of `Listener` is called. Here a subscriber is created to listen to ultrasonic information on the `distance` topic on the ROS network. Furthermore, a publisher is created to publish on `action` when deemed necessary to command the robot. There is also a ParameterTree initialized here, which is used to listen to any ROS parameters. This method looks at the ROS parameter "alert_distance" and if a reading on the "distance" ROS topic is below it, a command is published on the "action" ROS topic to change the robot trajectory.
- Parameters:
    - `Subscriber subscriber`: listens to data of type `sensor_msgs\Range` on the "distance" topic.
    - `ParameterTree params`: stores all the retrieved parameters.
    - `paramsDistance`: stores the alert distance value.

#### `updateReading(final String textyText)`
This method updates the `ultrasonicReading` TextView on `RobotController`.
- Parameters:
    - `String textyText`: the distance displayed on screen.

#### `updateState(final String textyText)`
This method updates the `robotState` TextView on `RobotController`.
- Parameters:
    - `String textyText`: the message to be displayed on screen.

#### `publish()`
This method publishes the message "f" for "freestyle movement on the "action" ROS topic.
This class is the ROS talker node mainly used to publish commands to the ROS network. `Talker` extends [`AbstractNodeMain`]:(http://docs.ros.org/hydro/api/rosjava_core/html/classorg_1_1ros_1_1node_1_1AbstractNodeMain.html).

#### `onStart(final ConnectedNode connectedNode)`
This method is called once an instance of `Talker` is called. Here the two publishers `publisher` and `publisherAbort` are initialized. The initializations include specifying the topic that will be published on as well as its data type. `publish` is used to issue commands for moving the robot, while `publishToAbort` is used to abort any commands published on `publish` should that deem necessary.

#### `publish(String message)`
This method is public and can be accessed externally to publish a message on the `publisher` in a `Talker` instance.
- Parameters:
    - `Sting message`: the message to be published on `publisher`

#### `setPublisherAbort(String message)`
This method is public and can be accessed externally to publish a message on the `publisherAbort` in a `Talker` instance.
- Parameters:
    - `Sting message`: the message to be published on `publisherAbort`
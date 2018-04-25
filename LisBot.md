This class is the ROS listener node mainly used to listen to information on the ROS network. `ListBot` extends [`AbstractNodeMain`](http://docs.ros.org/hydro/api/rosjava_core/html/classorg_1_1ros_1_1node_1_1AbstractNodeMain.html).

#### `onStart(final ConnectedNode connectedNode)`
This method is called once an instance of Listener is called. Here a subscriber is created to listen to move_base robot status on a topic called move_base_bytestatus on the ROS network.
- Parameters:
    - `Subscriber subscriber`: listens to data of type `sensor_msgs\Int8` on the "move_base_bytestatus" topic.

#### `updateBotState(final java.lang.String textyText)`
This method updates the botState TextView on DeliveryBot.
- Parameters:
    - `String textyText`: the status to be shown.

#### `updateMoveBase(final java.lang.String textytext)`
This method updates the moveBase TextView on DeliveryBot.
- Parameters:
    - `String textyText`: the status to be displayed on screen.
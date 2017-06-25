This service receives the final destination SMS from TaskActivity, it then uses the SMS to start LocationHelper. LocationHelper, finds the robot's current location and returns it to NavigationService. Afterwards, the service starts DataParser by passing the current location and final destination to it. DataParser returns the navigation route points to NavigationService. Finally, NavigationService uses the location points to calculate the robot's bearing to the next location point in the route, as well as the distance from the robot to the final destination. Those two pieces of information are then passed back to TaskActivity, which based on, will move the robot accordingly.
 
It is necessary to note that NavigationService creates its own thread and it keeps repeating infinitely every four seconds, until the robot reaches its destination. 

<p align="center">
<img src="https://github.com/AGKhalil/Cellphone_Robot/blob/master/wiki_images/myRobot/NavigationServiceFlowchart.png">
</p>
<p align="center">
Figure 1: Front view of Lily
</p>

https://github.com/AGKhalil/Cellphone_Robot/blob/master/wiki_images/myRobot/NavigationServiceFlowchart.png
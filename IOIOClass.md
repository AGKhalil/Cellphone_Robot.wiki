This class is responsible for setting up the communication between the phone and the IOIO board. It establishes a loop that keeps sending out information to the board. In this class, all the pins required to control the motors are defined. There is a public setter method in this class that allows an external class to change the motors directions. This method is primarily used by TaskActivity to move the robot. For more info go to this [page](https://github.com/AGKhalil/Cellphone_Robot/wiki/IOIOClass).

<p align="center">
<img src="https://github.com/AGKhalil/Cellphone_Robot/blob/master/wiki_images/myRobot/IOIOClassFlowchart.png">
</p>
<p align="center">
Figure 1: myRobot flowchart
</p>
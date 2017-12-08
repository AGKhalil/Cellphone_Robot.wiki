In this wiki you will find documentation for each major class/activity/service in the project. The idea is to provide a good understanding of the code flow and how everything interacts with one another. Please read the README for a guide on how to setup the project and use it. Furthermore, the code itself is heavily commented providing further insight into our work.

# Code Structure
## [Code Setup]
This section includes the different tasks that had to be done prior to creating any of the classes used in this app. Without these preparations, none of these classes will function. This section discusses the app dependencies and android manifest. For more info go to this [page](https://github.com/AGKhalil/Cellphone_Robot/wiki/Code-Setup).

[Code Setup]: https://github.com/AGKhalil/Cellphone_Robot/wiki/Code-Setup

## [TaskActivity]
TaskActivity is the app's Main Activity. Here the app's view is set up, an instance of IOIOClass is created and controlled, NavigationService is called, the picture is taken, and is uploaded to Twitter. This is the app's main hub. The instance of the IOIOClass represents the robot itself, by controlling this instance, the activity controls the actual robot’s movements. NavigationService is the service class responsible for obtaining all the GPS coordinates and routes needed to move the robot. For more info go to this [page](https://github.com/AGKhalil/Cellphone_Robot/wiki/TaskActivity).

[TaskActivity]: https://github.com/AGKhalil/Cellphone_Robot/wiki/TaskActivity

## [NavigationService]
This service receives the final destination SMS from TaskActivity, it then uses the SMS to start LocationHelper. LocationHelper, finds the robot's current location and returns it to NavigationService. Afterwards, the service starts DataParser by passing the current location and final destination to it. DataParser returns the navigation route points to NavigationService. Finally, NavigationService uses the location points to calculate the robot's bearing to the next location point in the route, as well as the distance from the robot to the final destination. Those two pieces of information are then passed back to TaskActivity, which based on, will move the robot accordingly.
 
It is necessary to note that NavigationService creates its own thread and it keeps repeating infinitely every four seconds, until the robot reaches its destination. For more info go to this [page](https://github.com/AGKhalil/Cellphone_Robot/wiki/NavigationService).

[NavigationService]: https://github.com/AGKhalil/Cellphone_Robot/wiki/NavigationService

## [LocationHelper]
This helper class finds the robot’s current location every 750ms. The location found is returned to the NavigationService for further processing. The way NavigationService receives back the robot's current location is by accessing the public variables of LocationHelper. For more info go to this [page](https://github.com/AGKhalil/Cellphone_Robot/wiki/LocationHelper).

[LocationHelper]: https://github.com/AGKhalil/Cellphone_Robot/wiki/LocationHelper

## [IOIOClass]
This class is responsible for setting up the communication between the phone and the IOIO board. It establishes a loop that keeps sending out information to the board. In this class, all the pins required to control the motors are defined. There is a public setter method in this class that allows an external class to change the motors directions. This method is primarily used by TaskActivity to move the robot. For more info go to this [page](https://github.com/AGKhalil/Cellphone_Robot/wiki/IOIOClass).

[IOIOClass]: https://github.com/AGKhalil/Cellphone_Robot/wiki/IOIOClass

## [IncomingSms]
This class is on the lookout for any incoming SMS messages when the app is on. Once it receives an SMS, it sends the message to TaskActivity through an EventBus. For more info go to this [page](https://github.com/AGKhalil/Cellphone_Robot/wiki/IncomingSms).

[IncomingSms]: https://github.com/AGKhalil/Cellphone_Robot/wiki/IncomingSms

## [DataParser]
This helper class is used to parse the data retrieved from the Google API and returns it to NavigationService as an array list. For more info go to this [page](https://github.com/AGKhalil/Cellphone_Robot/wiki/DataParser).

[DataParser]: https://github.com/AGKhalil/Cellphone_Robot/wiki/DataParser

## [SocialPost]
This class is in charge of posting to social media. For more info go to this [page](https://github.com/AGKhalil/Cellphone_Robot/wiki/SocialPost).

[SocialPost]: https://github.com/AGKhalil/Cellphone_Robot/wiki/SocialPost
Welcome to the Cellphone_Robot and the myRobot wiki! In this wiki you will find all the documentation regarding the project. Please feel free to contact us in case you find any typos or errors, or in case you have any questions. Enjoy!

The goal of this project is to explore the capabilities and influence of autonomous cellphone robotics. To do so, this team is developing an android app that can control and operate robots to perform different tasks. Currently there is one robot that has been built and tested. The robot is a small car with an android cell phone mounted on top of it. The app allows the robot to take in a destination, sent to it through SMS, and navigate to the final destination. There is currently no obstacle avoidance functionality in the app, the robot merely travels from A to B using GPS and the data obtained from Google Directions API; however, through further development, obstacle avoidance may be implemented.

The app in discussion here is called myRobot.

## User Documentation
### External Resources
#### Hardware
* [IOIO Wiki] - Much of this project depends heavily on the IOIO OTG board. It is what allows the cellphone to access and control the robot.
* [Starter Robot Kit] - The first robot built and tested; developed by Makeblock. 

[IOIO Wiki]: https://github.com/ytai/ioio/wiki
[Starter Robot Kit]: http://www.makeblock.com/starter-robot-kit

#### Software
* [Google Directions API] - The GPS information used for navigation within myRobot is obtained from this API.
* [Android Studio] - This is the IDE currently being used for the project.

[Google Directions API]: https://developers.google.com/maps/documentation/directions/
[Android Studio]: https://developer.android.com/studio/index.html

### Documentation
* [Lily] - This is the documentation for the first robot built, which is called Lily. This documentation explains how everything is assembled and connected.
* [myRobot] - This is the android app developed for this project. So far it has only been tested on Lily.

[Lily]: https://github.com/AGKhalil/Cellphone_Robot/wiki/Lily
[myRobot]: https://github.com/AGKhalil/Cellphone_Robot/wiki/myRobot-Code-Structure

### Open Source Code Implemented In This Project
Much of the myRobot code has been derived from multiple other fantastic projects and tutorials on the web. Below are the links to each.
- [Android Tutorial Point](https://www.androidtutorialpoint.com/intermediate/google-maps-draw-path-two-points-using-google-directions-google-map-android-api-v2/) - This tutorial provides a great walkthrough regarding implementing Google Directions API and decoding the resulting output. Most of the code in [DataParser](https://github.com/AGKhalil/Cellphone_Robot/wiki/DataParser) and [LocationHelper](https://github.com/AGKhalil/Cellphone_Robot/wiki/LocationHelper) are derived from this tutorial.
- [Android Example Developer Blogs](http://androidexample.com/Incomming_SMS_Broadcast_Receiver_-_Android_Example/index.php?view=article_discription&aid=62) - This tutorial creates a simple app that receives SMS messages. [IncomingSms](https://github.com/AGKhalil/Cellphone_Robot/wiki/IncomingSms) is heavily derived from this tutorial.
- [Ailgorbot](https://github.com/ailgorbot/AilgorRC) - This repository includes a code for a project very similar to this. A lot of the code in [IOIOClass](https://github.com/AGKhalil/Cellphone_Robot/wiki/IOIOClass) is derived from Ailgorbot's project.
- [Java2s](http://www.java2s.com/Open-Source/Android_Free_Code/Map/sdk/com_esri_android_mapsapp_toolsCompass_java.htm) - This tutorial provides a walkthrough to creating a compass app. The compass code in [NavigationService](https://github.com/AGKhalil/Cellphone_Robot/wiki/NavigationService) is mostly derived from this project.
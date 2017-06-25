Lily was the first robot built for this project. Her version of the myRobot app is slightly different from what the rest of the wiki documents. myRobot's initial iteration was less structured and modular than the current version. If you are interested in reading about Lily and her version of myRobot, please checkout this [research paper](https://github.com/AGKhalil/Cellphone_Robot/blob/master/Cell%20Phone%20Robot%20Paper.pdf).

She must be able to drive around between buildings with ease. She must be stable, durable, and able to travel across multiple terrain. Lily was built using a [Makeblock robot kit] and a few additional parts. The kit includes multiple beams of various sizes. The beams are very sturdy and include multiple threaded and unthreaded holes for flexible assembly of the chassis. Furthermore, the kit includes two 25mm DC motors, so an additional two had to be purchased. A full assembly of the robot chassis is shown in Figures 1 and 2. The four-wheel drive provides the robot with enough torque to traverse the streets with ease.

<p align="center">
<img src="https://github.com/AGKhalil/Cellphone_Robot/blob/master/wiki_images/Lily/FrontShot.png" width="400">
</p>
<p align="center">
Figure 1: Front view of Lily
</p>

<p align="center">
<img src="https://github.com/AGKhalil/Cellphone_Robot/blob/master/wiki_images/Lily/BackShot.png" width="400">
</p>
<p align="center">
Figure 2: Back view of Lily
</p>

[Makeblock robot kit]: http://www.makeblock.com/starter-robot-kit

## Hardware
After the chassis was built, three platforms were added as shown in Figure 3. The first platform is for the 9.6V battery, the second is for the [IOIO OTG] board and two [L298N] drivers, and the third is for the Android phone holder.

[L298N]: http://www.instructables.com/id/Control-DC-and-stepper-motors-with-L298N-Dual-Moto/
[IOIO OTG]: https://www.sparkfun.com/products/retired/11343

<p align="center">
<img src="https://github.com/AGKhalil/Cellphone_Robot/blob/master/wiki_images/Lily/PlatformSetup.png" width="800">
</p>
<p align="center">
Figure 3: Lily's platform setup
</p>

<p align="center">
<img src="https://github.com/AGKhalil/Cellphone_Robot/blob/master/wiki_images/Lily/SecondPlatform.png" width="700">
</p>
<p align="center">
Figure 4: View of the second platform
</p>

The assembly instructions are from the Makeblock robot kit. There is a slight addition to their set of [instructions], which will be mentioned at the end. The differences between their version of the robot and the one built are:
* The one built has four wheels instead of three. The back two wheels are identical to the front two.
* The one built has three platforms rather than just two.

[instructions]: https://github.com/Makeblockofficial/AssemblyInstructions/blob/master/Starter_Robot_Kit_Bluetooth_Instruction.pdf

## Connections
The schematic shown in [here] represents the circuitry connections. There are two L298N motor drivers for the four robots, two motors per driver. The drivers are then connected to the IOIO board, which is connected to the Android phone. The schematic shows a different version from the IOIO board used. Figure 3 shows the connection between the IOIO OTG board and the android phone. A micro-A to USB-A cable and a micro-B cable were used in tandem to achieve the connection.
There are a few points that must be kept in mind to achieve a viable connection between the IOIO and its respective phone. The “USB Debugging” must be off in the Developer Options on the phone. Additionally, the limiting charge current must be clockwise, as shown in Figure 4, to allow USB connection to fall through.

[here]: https://github.com/AGKhalil/Cellphone_Robot/blob/master/wiki_images/Lily/ConnectionsDiagram.png
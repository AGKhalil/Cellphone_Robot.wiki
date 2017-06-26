This class is heavily derived from the following tutorial [Ailgorbot](https://github.com/ailgorbot/AilgorRC).

This class is responsible for setting up the communication between the phone and the IOIO board. It establishes a loop that keeps sending out information to the board. In this class, all the pins required to control the motors are defined. There is a public setter method in this class that allows an external class to change the motors directions. This method is primarily used by TaskActivity to move the robot. 

<p align="center">
<img src="https://github.com/AGKhalil/Cellphone_Robot/blob/master/wiki_images/myRobot/IOIOClassFlowchart.png">
</p>
<p align="center">
IOIOClass flowchart
</p>

## Extensions & Implementations
This class extends BaseIOIOLooper, which allows for the basic IOIO functionality. Furthermore, this class implements IOIOLooperProvider, which allows an external class to create and control an instance of IOIOClass.

```java
class IOIOClass extends BaseIOIOLooper implements IOIOLooperProvider {
```

## Public Variables
Below is a list of the public variables used in IOIOClass. It is best they are defined in this section as they will be mentioned repeatedly across the code.

```java
    // Motor DC : Right Forward.
    private DigitalOutput INA1F; // L298n In 1
    private DigitalOutput INA2F; // L298n In 2
    private PwmOutput ENAF; // L298n Enable 1

    // Motor DC : Right Rear.
    private DigitalOutput INA1R; // L298n In 1
    private DigitalOutput INA2R; // L298n In 2
    private PwmOutput ENAR; // L298n Enable 1

    // Motor DC : Left Forward.
    private DigitalOutput INA3F; // L298n In 3
    private DigitalOutput INA4F; // L298n In 4
    private PwmOutput ENBF; // L298n Enable 2

    // Motor DC : Left Rear.
    private DigitalOutput INA3R; // L298n In 3
    private DigitalOutput INA4R; // L298n In 4
    private PwmOutput ENBR; // L298n Enable 2

    // All motors are initialized to stop.
    private boolean FMotorLeft = false;
    private boolean FMotorRight = false;
    private float FRightSpeed = 0;
    private float FLeftSpeed = 0;
    private boolean RMotorLeft = false;
    private boolean RMotorRight = false;
    private float RRightSpeed = 0;
    private float RLeftSpeed = 0;

    // These strings are used as commands.
    private static final String FORWARDS = "forwards";
    private static final String RIGHT = "right";
    private static final String LEFT = "left";
    private static final String STOP = "stop";

    private IOIOAndroidApplicationHelper helper;  // This helper is necessary to start the IOIOClass
            // loop from another class, TaskActivity.
```

## Constructor
This constructor is used to create an instance of IOIOClass as well as the helper.

```java
    IOIOClass(TaskActivity mTheGui) {
        helper = new IOIOAndroidApplicationHelper(mTheGui, this);
    }
```

## Methods
### `setup()`
This method is used to set up all the IOIO pins.

```java
    @Override
    protected void setup() throws ConnectionLostException, InterruptedException {
        try {
            // Motor DC : Right Forward.
            INA1F = ioio_.openDigitalOutput(1);
            INA2F = ioio_.openDigitalOutput(2);
            ENAF = ioio_.openPwmOutput(3, 100);

            // Motor DC : Right Rear.
            INA1R = ioio_.openDigitalOutput(11);
            INA2R = ioio_.openDigitalOutput(12);
            ENAR = ioio_.openPwmOutput(7, 100);

            // Motor DC : Left Forward.
            INA3F = ioio_.openDigitalOutput(4);
            INA4F = ioio_.openDigitalOutput(5);
            ENBF = ioio_.openPwmOutput(6, 100);

            // Motor DC : Left Rear.
            INA3R = ioio_.openDigitalOutput(13);
            INA4R = ioio_.openDigitalOutput(14);
            ENBR = ioio_.openPwmOutput(10, 100);
        } catch (ConnectionLostException e) {
            throw e;
        }
    }
```

### `loop()`
This method is the loop that keeps sending out commands to the IOIO pins.

```java
    @Override
    public void loop() throws ConnectionLostException, InterruptedException {
        ioio_.beginBatch();  // Used when multiple pins are commanded at once.
        try {
            // Right motor forward.
            ENBF.setDutyCycle(FRightSpeed);
            INA4F.write(FMotorRight);
            INA3F.write(!FMotorRight);

            // Left motor rear.
            ENBR.setDutyCycle(RLeftSpeed);
            INA4R.write(RMotorLeft);
            INA3R.write(!RMotorLeft);

            // Left motor forward.
            ENAF.setDutyCycle(FLeftSpeed);
            INA2F.write(FMotorLeft);
            INA1F.write(!FMotorLeft);

            // Right motor rear.
            ENAR.setDutyCycle(RRightSpeed);
            INA2R.write(RMotorRight);
            INA1R.write(!RMotorRight);

            Thread.sleep(10);
        } catch (InterruptedException e) {
            ioio_.disconnect();
        } catch (ConnectionLostException e) {
            throw e;
        } finally {
            ioio_.endBatch();
        }

    }
```

### `setMotion()`
This method is used to change the motors' directions and speeds based on a string command. This method is publicly accessible by other classes, such as TaskActivity.

```java
    void setMotion(String direction) {
        switch (direction) {
            case FORWARDS:
                FLeftSpeed = (float) 0.6;
                FRightSpeed = (float) 0.6;
                FMotorLeft = true;
                FMotorRight = false;

                RLeftSpeed = (float) 0.6;
                RRightSpeed = (float) 0.6;
                RMotorLeft = true;
                RMotorRight = false;
                break;
            case RIGHT:
                FLeftSpeed = (float) 0.4;
                FRightSpeed = (float) 0.4;
                FMotorLeft = true;
                FMotorRight = true;

                RLeftSpeed = (float) 0.4;
                RRightSpeed = (float) 0.4;
                RMotorLeft = true;
                RMotorRight = true;
                break;
            case LEFT:
                FLeftSpeed = (float) 0.4;
                FRightSpeed = (float) 0.4;
                FMotorLeft = false;
                FMotorRight = false;

                RLeftSpeed = (float) 0.4;
                RRightSpeed = (float) 0.4;
                RMotorRight = false;
                RMotorLeft = false;
                break;
            case STOP:
                FLeftSpeed = 0;
                FRightSpeed = 0;

                RLeftSpeed = 0;
                RRightSpeed = 0;
                break;
        }
    }
```

### `createIOIOLooper()`
This method is necessary for the IOIOLooperProvider implementation.

```java
    @Override
    public IOIOLooper createIOIOLooper(String connectionType, Object extra) {
        return this;
    }
```

### `getIOIOAndroidApplicationHelper()`
This method is used to allow an external class to access the helper to be able to create an instance of the IOIOClass.

```java
    IOIOAndroidApplicationHelper getIOIOAndroidApplicationHelper() {
        return helper;
    }
```
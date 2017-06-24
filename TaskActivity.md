TaskActivity is the app's Main Activity. Here the app's view is set up, an instance of IOIOClass is created and controlled, NavigationService is called, the picture is taken, and is uploaded to Twitter. This is the app's main hub. The instance of the IOIOClass represents the robot itself, by controlling this instance, the activity controls the actual robot’s movements. NavigationService is the service class responsible for obtaining all the GPS coordinates and routes needed to move the robot. 

<p align="center">
<img src="https://github.com/AGKhalil/Cellphone_Robot/blob/master/wiki_images/myRobot/TaskActivityFlowchart.png" width="400">
</p>
<p align="center">
Figure 1: TaskActivity flowchart
</p>

## Extensions and Implementations
Given that this is the Main Activity, it necessary that it extends AppCompatActivity, which allows the app to use the Support Library. This library allows the app to utilize functionality from earlier or newer versions of the Android platform.

TaskActivity has only one implementation, CameraFragmentResultListener. To use this implementation some methods must be included in the code and overridden; these are: onVideoRecorded() and onPhotoTaken(). The snippet below shows the extensions and implementations used for this class.

`public class TaskActivity extends AppCompatActivity implements CameraFragmentResultListener {`

## Public Variables
Below is a list of the public variables used in TaskActivity. It is best they are defined in this section as they will be mentioned repeatedly across the code.

```java
public String TAG = "TaskActivity";
    private Intent mIntent; // The intent that starts the NavigationService.
    public float direction; // The robot's bearing to the next location point.
    public String message;  // The SMS message passed in through the EventBus.
    IOIOClass myRobot;  // An instance of the robot. A setter method will be used on this instance
            // to move the robot.
    public static final String FORWARDS = "forwards";   // A string command to move forwards.
    public static final String RIGHT = "right"; // A string command to turn right.
    public static final String LEFT = "left";   // A string command to turn left.
    public static final String STOP = "stop";   // A string command to stop.
    public String motionDirection = "not moving";  // An initialization of the direction the robot
            // is moving in.
    public final CameraFragment cameraFragment =
            CameraFragment.newInstance(new Configuration.Builder().build()); // A camera fragment
            // used to take the picture.
    private SocialPost postToMedia = new SocialPost(message); // Social media object that posts to
            // social media.
```

## Methods and Classes
### `onCreate()`
This method sets up the entire app, from the different intents that will be issued throughout its lifecycle to the main XML file that is issued to the user.

```java
@Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_task); // Sets the XML view file that appears to the user.
        mIntent = new Intent(this, NavigationService.class); // Associates mIntent with
                // NavigationService.
        myRobot = new IOIOClass(this); // Creates the robot instance from IOIOClass.
        myRobot.getIOIOAndroidApplicationHelper().create(); // Retrieves the IOIO helper, which is
                // responsible for starting the IOIO loop from another class, and creates it.
                // This allows TaskActivity to access the IOIOClass instance.


        // This IF block insures the camera permission is granted.
        if (ActivityCompat.checkSelfPermission(this, Manifest.permission.CAMERA) != PackageManager.
                        PERMISSION_GRANTED) {
            // TODO: Consider calling
            //    ActivityCompat#requestPermissions
            // here to request the missing permissions, and then overriding
            //   public void onRequestPermissionsResult(int requestCode, String[] permissions,
            //                                          int[] grantResults)
            // to handle the case where the user grants the permission. See the documentation
            // for ActivityCompat#requestPermissions for more details.

            Toast.makeText(this, "Grant camera permission please.", Toast.LENGTH_LONG).show();
            return;
        }

        // Attaches the camera fragment to the XML file so the user can see it.
        getSupportFragmentManager().beginTransaction()
                .replace(R.id.content, cameraFragment, "TheCameraThing")
                .commit();
    }
```


### `BroadcastReciever()`
This BroadcastReceiver starts when an intent is sent from NavigationActivity to TaskActivity. It is responsible for receiving the data sent from NavigationActivity. As shown in the code snippet below, the robot stops after 150ms when the robot is turning and after 3s when the robot is going forward.

```java
private BroadcastReceiver broadcastReceiver = new BroadcastReceiver() {
        @Override
        // onReceive receives the intent from NavigationService
        public void onReceive(Context context, Intent intent) {
            Log.d(TAG, "onReceive: Broadcasting");
            updateUI(intent); // The updateUI method is started. It needs the received intent to be
                    // passed to it.

            // This IF block stops the robot after 150ms after a command is issued for it to turn
                    // left or right. Else if the robot is moving forwards, it will stop the robot
                    // after 3 seconds.
            if (motionDirection.equals(RIGHT) || motionDirection.equals(LEFT)) {
                // This handler block runs a certain code after a period of time, in this case it
                        // stops the robot after 150ms and updates the TextViews on the main screen.
                final Handler handler = new Handler();
                handler.postDelayed(new Runnable() {
                    @Override
                    public void run() {
                        myRobot.setMotion(STOP);
                        motionDirection = STOP;
                        TextView directionTextView = (TextView) findViewById(R.id.bearingToDis);
                        directionTextView.setText("Direction: " + direction);

                        TextView motionTextView = (TextView) findViewById(R.id.motion);
                        motionTextView.setText("I am moving: " + motionDirection);
                    }
                }, 150);
            } else {
                // This handler block runs a certain code after a period of time, in this case it
                        // stops the robot after 3s and updates the TextViews on the main screen.
                final Handler handler = new Handler();
                handler.postDelayed(new Runnable() {
                    @Override
                    public void run() {
                        myRobot.setMotion(STOP);
                        motionDirection = STOP;
                        TextView directionTextView = (TextView) findViewById(R.id.bearingToDis);
                        directionTextView.setText("Direction: " + direction);

                        TextView motionTextView = (TextView) findViewById(R.id.motion);
                        motionTextView.setText("I am moving: " + motionDirection);
                    }
                }, 3000);
            }
        }
    };
```


### Lifecycle Methods
These methods ensure that the app’s lifecycle doesn’t get messed up due to interruptions from the phone. They ensure that if the user leaves the app and returns, or if the user receives an email or a phone call, the app won’t crash.

```java
/**
     * This method insures the app's lifecycle doesn't get messed up if the app is restarted due to
     * a global event occurring, i.e. the phone's orientation is flipped, an SMS or an email
     * is received, a call is incoming, etc.
    */
    @Override
    public void onStart() {
        super.onStart();
        EventBus.getDefault().register(this);
        myRobot.getIOIOAndroidApplicationHelper().start();
    }

    /**
     * This method insures the app's lifecycle doesn't get messed up if the app is stopped due to
     * a global event occurring, i.e. the phone's orientation is flipped, an SMS or an email
     * is received, a call is incoming, etc.
    */
    @Override
    public void onStop() {
        super.onStop();
        EventBus.getDefault().unregister(this);
        myRobot.getIOIOAndroidApplicationHelper().stop();
    }

    /**
     * This method insures the app's lifecycle doesn't get messed up if the app is paused due to
     * a global event occurring, i.e. the phone's orientation is flipped, an SMS or an email
     * is received, a call is incoming, etc.
    */
    @Override
    public void onPause() {
        super.onPause();
        unregisterReceiver(broadcastReceiver);
        stopService(mIntent);
    }

    /**
     * This method insures the app's lifecycle doesn't get messed up if the app is returned to after
     * a global event occurs, i.e. the phone's orientation is flipped, an SMS or an email is
     * received, a call is incoming, etc.
    */
    @Override
    public void onResume() {
        super.onResume();
        startService(mIntent);
        registerReceiver(broadcastReceiver, new IntentFilter(NavigationService.BROADCAST_ACTION));
    }
```


### `updateUI()`
This method is where the commands are issued to move the robot. The intent passed to this method is from NavigationService, which contains two parameters, direction and distance. Direction is used to orient the robot and move it in the correct direction. Distance is the distance between the robot and its final destination, it is used to stop the robot when it is 5m away from the target and take a picture.

```java
private void updateUI(Intent intent) {
        direction = intent.getFloatExtra("direction", 0.0f); // obtains the direction parameter from
            // the intent passed by NavigationService.
        double distance = intent.getDoubleExtra("distance", 0.0f); // obtains the distance parameter
        // from the intent passed by NavigationService.

        // This IF block sets the robot's motion based on the next location's bearing with respect
                // to the robot. If the robot is within 5m from the destination, the robot will
                // stop and take a picture.
        if (!(distance < 5 && distance > 0)) {
            if (direction > 350 || direction < 10) {
                myRobot.setMotion(FORWARDS); // A setter method that sets the robot's motion.
                motionDirection = FORWARDS;
            } else if (direction < 350 && direction > 180) {
                myRobot.setMotion(RIGHT);
                motionDirection = RIGHT;
            } else if (direction < 180 && direction > 10) {
                myRobot.setMotion(LEFT);
                motionDirection = LEFT;
            }
        } else {
            myRobot.setMotion(STOP);
            motionDirection = "I have arrived to destination.";
            new Handler().postDelayed(new Runnable() {
                @Override
                public void run() {
                    cameraFragment.takePhotoOrCaptureVideo(TaskActivity.this,
                            "/storage/self/primary", "thePicture001");
                }
            }, 5000);
        }

        Log.d("OUTSIDE", String.valueOf(direction));  // Used for debugging.

        // This block updates the user with the phone's direction to the next point. Used for
                // debugging.
        TextView directionTextView = (TextView) findViewById(R.id.bearingToDis);
        directionTextView.setText("Direction: " + direction);

        // This block updates the user with the phone's motion to the next point. Used for
        // debugging.
        TextView motionTextView = (TextView) findViewById(R.id.motion);
        motionTextView.setText("I am moving: " + motionDirection);

        // This block updates the user with the phone's distance to the final destination. Used for
        // debugging.
        TextView distanceTextView = (TextView) findViewById(R.id.distanceToFinal);
        distanceTextView.setText("I am: " + distance + "m away.");
    }
```


### `onVideoRecorded()`
This method must be included for CameraFragmentResultListener to be implemented.  This method would be used if the goal is to record a video.

```java
@Override
    public void onVideoRecorded(String filePath) {
        Toast.makeText(this, "Video", Toast.LENGTH_SHORT).show();
    }
```


### `onPhotoTaken()`
This method is triggered when a picture is taken. Here the picture is uploaded to Twitter.

```java
@Override
    public void onPhotoTaken(byte[] bytes, String filePath) {
        Toast.makeText(this, "Photo: " + bytes.length + filePath, Toast.LENGTH_SHORT).show();

        // This is the background task in charge of accessing Twitter and uploading the picture to
                // it.
        new AsyncTask<String, Void, Void>() {

            @Override
            protected Void doInBackground(String... params) {
                postToMedia.postToTwitter(params);
                return null;
            }
        }.execute(filePath);
    }
```


### `onRecieverEvent`
This class receives the SMS sent by the EventBus triggered by IncomingSms. It is important to note that this is not a method, but a class.

```java
static class OnReceiverEvent {
        private String smsMessage;

        OnReceiverEvent(String sms) {
            this.smsMessage = sms;
        }

        String getSmsMessage() {
            return smsMessage;
        }
    }
```


### `onSmsRecieved()`
This method is triggered when TaskActivity receives the SMS. Here the NavigationService is started.

```java
@Subscribe
    public void onSmsReceived(OnReceiverEvent event) {
        message = event.getSmsMessage();

        // This IF block ensures the SMS is not null. If not, the service starts.
        if (message != null) {
            callNavigationService(message);
        }
    }
```


### `callNavigationService()`
This is the method that starts the NavigationService by filing the mIntent when called.

```java
private void callNavigationService(String message) {
        mIntent.putExtra("message", message); // The SMS, which is the destination name, is passed
                // to NavigationService, because it needs it to file the API request.
        Log.d(TAG,"callNavigationService");
        this.startService(mIntent);  // This line is what actually starts the NavigationService.
    }
```
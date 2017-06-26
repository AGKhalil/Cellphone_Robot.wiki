This class is heavily derived from the following tutorial [Android Example Developer Blogs](http://androidexample.com/Incomming_SMS_Broadcast_Receiver_-_Android_Example/index.php?view=article_discription&aid=62).

This class is on the lookout for any incoming SMS messages when the app is on. Once it receives an SMS, it sends the message to TaskActivity through an EventBus. 

<p align="center">
<img src="https://github.com/AGKhalil/Cellphone_Robot/blob/master/wiki_images/myRobot/IncomingSmsFlowchart.png">
</p>
<p align="center">
myRobot flowchart
</p>

## Extensions & Implementations
This class only extends BroadcastReciever, which allow it to receive SMS messages sent to the phone.

```java
public class IncomingSms extends BroadcastReceiver {
```

## Public Variables
This class contains only one public variable.

```java
public String message;  // The SMS variable.
```

## Constructor
This class has a very basic constructor to allow an instance of it to be created.

```java
    public IncomingSms () {
    }
```

## Methods
### `onReceive()`
This method receives the SMS and sends it to TaskActivity as an EventBus.

```java
    public void onReceive(Context context, Intent intent) {
        // Retrieves a map of extended data from the intent.
        final Bundle bundle = intent.getExtras();
        try {
            if (bundle != null) {
                final Object[] pdusObj = (Object[]) bundle.get("pdus");

                for (int j = 0; j < pdusObj.length; j++) {

                    SmsMessage currentMessage = SmsMessage.createFromPdu((byte[]) pdusObj[j]);
                    String phoneNumber = currentMessage.getDisplayOriginatingAddress();

                    String senderNum = phoneNumber;
                    message = currentMessage.getDisplayMessageBody();

                    Log.i("SmsReceiver", "senderNum: " + senderNum + "; message: " + message);

                    // This block takes care of sending the SMS to TaskActivity.
                    EventBus.getDefault().post(new TaskActivity.OnReceiverEvent(message));
                    Toast toast = Toast.makeText(context, message, Toast.LENGTH_SHORT);
                    toast.show();
                }
            }
        } catch (Exception e) {
            Log.e("SmsReceiver", "Exception smsReceiver" + e);
        }
    }
```
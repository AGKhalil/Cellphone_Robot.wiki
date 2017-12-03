# Slack Service
This script provides a service class which could receive messages 
and send messages on Slack in the background. This class is written
in Kotlin.
Make sure you add the following line to your `bu.ild.gradle`. The slack project 
can be found [here](https://github.com/pschroen/slack-api-android).


```gradle
allprojects {
    repositories {
        maven { url 'https://jitpack.io' }
    }
}
```

and:

```gradle
dependencies {
    compile 'com.github.pschroen:slack-api-android:c66cc8d997'
}
```

## `class SlackService : Service()`

#### Parameters
* `slackToken:String` is where you store your slack bot token. Check [here]() to 
get your token.
* `mWebApiClient:SlackWebApiClient`  is Slack api client.
* `webSocketUrl` is socket URL.
* `mRtmClient:SlackRealTimeMessagingClient` is Slack messageing 
client.

The Java usage is replicated from the slack project as below.
```java
final String slackToken = mSharedPref.getString("slack_token", "");

mWebApiClient = SlackClientFactory.createWebApiClient(slackToken);
String webSocketUrl = mWebApiClient.startRealTimeMessagingApi().findPath("url").asText();
mRtmClient = new SlackRealTimeMessagingClient(webSocketUrl);

mRtmClient.addListener(Event.HELLO, new EventListener() {

    @Override
    public void onMessage(JsonNode message) {
        Authentication authentication = mWebApiClient.auth();
        mBotId = authentication.getUser_id();

        System.out.println("User id: " + mBotId);
        System.out.println("Team name: " + authentication.getTeam());
        System.out.println("User name: " + authentication.getUser());
    }
});

mRtmClient.addListener(Event.MESSAGE, new EventListener() {

    @Override
    public void onMessage(JsonNode message) {
        String channelId = message.findPath("channel").asText();
        String userId = message.findPath("user").asText();
        String text = message.findPath("text").asText();

        if (userId != null && !userId.equals(mBotId)) {
            Channel channel;
            try {
                channel = mWebApiClient.getChannelInfo(channelId);
            } catch (SlackResponseErrorException e) {
                channel = null;
            }
            User user = mWebApiClient.getUserInfo(userId);
            String userName = user.getName();

            System.out.println("Channel id: " + channelId);
            System.out.println("Channel name: " + (channel != null ? "#" + channel.getName() : "DM"));
            System.out.println("User id: " + userId);
            System.out.println("User name: " + userName);
            System.out.println("Text: " + text);

            // Copy cat
            mWebApiClient.meMessage(channelId, userName + ": " + text);
        }
    }
});

mRtmClient.connect();
```

#### Functions

* `onCreate()` 
This function is where you initiate your slack messaging client and 
register your listener in yout `SlackRealTimeMessagingClient` to all kinds of message types. You are able 
to extract information received. A sample Kotlin listener is shown below.
```Kotlin
 mRtmClient!!.addListener(Event.HELLO, object : EventListener {
                override fun onMessage(message: JsonNode) {
                    val authentication = mWebApiClient!!.auth()
                    val mBotId = authentication.user_id
                    System.out.println("User id: " + mBotId)
                    System.out.println("Team name: " + authentication.team)
                    System.out.println("User name: " + authentication.user)
                }
            })
```

* `onStartCommand(intent: Intent?, flags: Int, startId: Int)`

This function would be called to send messages to a certain channel when you do the following in another service
or activity. 
```Kotlin
// Kotlin
val i = Intent(this, SlackService::class.java)
        i.putExtra("msg", msg)
        i.putExtra("channelID", channel)
        Log.d(CentralHub.TAG,"Send to slack"+ msg)
        startService(i)
```
- `msg` is the `String` message you would like to send and 
- `channel` is the channel ID where the message will be delivered.
    
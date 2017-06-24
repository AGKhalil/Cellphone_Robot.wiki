This section includes the different tasks that had to be done prior to creating any of the classes used in this app. Without these preparations, none of these classes will function. This section discusses the app dependencies and android manifest.

## Dependencies:
Many of the functionality and methods used in this app are externally imported. These imports are responsible for most of the app’s functionality such as: 
- Google Play Services, which allow the Google API interactions 
- The IOIO board libraries, which allow the app to communicate with the IOIO OTG board
- EventBus library, which facilitates class to class transaction of data
- Twitter library, which allows the app to access Twitter and post an image
- Camera fragment library, which allows the app to access the camera
- Basic android libraries, which allow the app to perform basic tasks
The code snippet below is extracted from the build.gradle file, it shows all the dependencies used in the construction of this app.

```
dependencies {
    compile fileTree(include: ['*.jar'], dir: 'libs')
    androidTestCompile('com.android.support.test.espresso:espresso-core:2.2.2', {
        exclude group: 'com.android.support', module: 'support-annotations'
    })
    compile 'com.android.support:appcompat-v7:25.3.1'
    compile 'com.android.support.constraint:constraint-layout:1.0.0-beta5'
    compile 'com.google.android.gms:play-services-location:10.2.1'
    compile 'com.google.firebase:firebase-messaging:10.2.1'
    compile 'com.google.android.gms:play-services-maps:10.2.1'
    compile 'com.google.maps.android:android-maps-utils:0.5+'
    compile 'org.greenrobot:eventbus:3.0.0'
    compile 'com.android.support:multidex:1.0.1'
    testCompile 'junit:junit:4.12'
    compile 'com.github.ytai.ioio:IOIOLibAndroidDevice:5.07'
    compile 'com.github.ytai.ioio:IOIOLibAndroidBluetooth:5.07'
    compile 'com.github.ytai.ioio:IOIOLibAndroidAccessory:5.07'
    compile 'com.github.ytai.ioio:IOIOLibAndroid:5.07'
    compile 'com.github.ytai.ioio:IOIOLibCore:5.07'
    compile 'com.yayandroid:LocationManager:2.0.1'
    compile 'com.github.florent37:camerafragment:1.0.4'
    compile 'org.twitter4j:twitter4j-core:4.0.6'
```

## Android Manifest
This file is responsible for ensuring all the necessary permissions for the app are present. These permissions are necessary for all the GPS and Google API interactions, as well as the Camera and internet access. The snippet below shows the all the necessary permissions.

```
<uses-permission android:name="android.Manifest.permission.ACCESS_FINE_LOCATION" />
    <uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
    <uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION"/>
    <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
    <uses-permission android:name="android.permission.INTERNET" />
    <uses-permission android:name="com.google.android.providers.gsf.permission.READ_GSERVICES" />
    <uses-permission android:name="android.permission.RECEIVE_SMS" />
    <uses-permission android:name="android.permission.READ_SMS" />
    <uses-permission android:name="android.permission.SEND_SMS" />
    <uses-permission android:name="android.permission.BLUETOOTH"/>
    <uses-permission android:name="android.permission.BLUETOOTH_ADMIN"/>
    <uses-permission android:name="android.permission.CAMERA" />
    <uses-permission android:name="android.permission.FLASHLIGHT" />
    <uses-permission android:name="android.permission.RECORD_AUDIO" />
    <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
    <uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE" />
```

Android manifest is also responsible for storing important values regarding the app such as its name, icon, theme, and google API key. The google API key is what allows the app to request data from the Google Directions API. This key can be created by following this [link].
	Once the key is created, it is important to provide it with the necessary access. Google has multiple tutorials on achieving this and it is a very simple step.
	Furthermore, in the manifest file the main activity is defined, as well as any classes that are services, file intents, or receive broadcasts. The code snippet below shows all of what has been mentioned.

[link]: https://console.developers.google.com/apis/dashboard?project=i-like-buffalo-wings&duration=PT1H

```
<application
        android:allowBackup="true"
        android:icon="@mipmap/ic_launcher"
        android:label="@string/app_name"
        android:roundIcon="@mipmap/ic_launcher_round"
        android:supportsRtl="true"
        android:theme="@style/AppTheme">

        <service android:enabled="true" android:name=".NavigationService" />
        <activity android:name=".TaskActivity">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />

                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>
        <!--
             The API key for Google Maps-based APIs is defined as a string resource.
             (See the file "res/values/google_maps_api.xml").
             Note that the API key is linked to the encryption key used to sign the APK.
             You need a different API key for each encryption key, including the release key that is used to
             sign the APK for publishing.
             You can define the keys for the debug and release targets in src/debug/ and src/release/. 
        -->
        <meta-data
            android:name="com.google.android.geo.API_KEY"
            android:value="@string/google_maps_key" />

        <receiver
            android:name=".IncomingSms"
            android:enabled="true"
            android:exported="true">
            <intent-filter>
                <action android:name="android.provider.Telephony.SMS_RECEIVED"></action>
            </intent-filter>
        </receiver>
    </application>
```
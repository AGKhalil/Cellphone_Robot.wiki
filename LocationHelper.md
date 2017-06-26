This class is heavily derived from the following tutorial [Android Tutorial Point](https://www.androidtutorialpoint.com/intermediate/google-maps-draw-path-two-points-using-google-directions-google-map-android-api-v2/).

This helper class finds the robot’s current location every 750ms. The location found is returned to the NavigationService for further processing. The way NavigationService receives back the robot's current location is by accessing the public variables of LocationHelper.

<p align="center">
<img src="https://github.com/AGKhalil/Cellphone_Robot/blob/master/wiki_images/myRobot/LocationHelperFlowchart.png">
</p>
<p align="center">
LocationHelper flowchart
</p>

## Extensions & Implementations
This class communicates with Google Api to retrieve its GPS location. Therefore, it has three implementations as follows.

```java
    class LocationHelper implements
        GoogleApiClient.OnConnectionFailedListener,
        GoogleApiClient.ConnectionCallbacks,
        LocationListener{
```

## Public Variables
Below are the public variables defined in this class.

```java
    GoogleApiClient mGoogleApiClient;  // This is the API client that interacts with the Google API.
    LatLng currentLocationLatLng;  // This variable stores the current location as a LatLng.
    double currentLocationLat;  // This is the current location latitude.
    double currentLocationLng;  // This is the current location longitude.
    private static Context c;  // The NavigationService Context.
    private static String TAG = "LocationHelper";
```

## Constructor
Constructor used to create an instance of LocationHelper and pass to it the NavigationService context.

```java
    LocationHelper(Context c){
        LocationHelper.c = c;
    }
```

## Methods
## `startLocationServices()`
This method checks for permission and then builds the GoogleApiClient.

```java
    void startLocationServices() {
        Log.d(TAG, "startLocationServices");
        // This IF block checks for permission and then builds the Google API client.
        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.M) {
            if (ContextCompat.checkSelfPermission(c,
                    Manifest.permission.ACCESS_FINE_LOCATION)
                    == PackageManager.PERMISSION_GRANTED) {
                buildGoogleApiClient();
            }
        } else {
            buildGoogleApiClient();
        }
    }
```

## `initLocation()`
This method files for a location request. It specifies the priority as high accuracy and uses ACCESS_FINE_LOCATION for best results. It also sets the time interval after which another location request will be filed.

```java
    private static void initLocation(LocationListener listener, GoogleApiClient apiClient) {

        Log.d(TAG, "initLocation");
        LocationRequest mLocationRequest = LocationRequest.create();
        mLocationRequest.setInterval(750);
        mLocationRequest.setFastestInterval(750);
        mLocationRequest.setPriority(LocationRequest.PRIORITY_HIGH_ACCURACY);
        if (ContextCompat.checkSelfPermission(c,
                Manifest.permission.ACCESS_FINE_LOCATION)
                == PackageManager.PERMISSION_GRANTED) {
            LocationServices.FusedLocationApi.requestLocationUpdates(apiClient, mLocationRequest,
                    listener);
        }

    }
```

## `buildGoogleApiClient()`
This method builds the Google Api Client and establishes the listener.

```java
    private synchronized void buildGoogleApiClient() {
        mGoogleApiClient = new GoogleApiClient.Builder(c)
                .addConnectionCallbacks(this)
                .addOnConnectionFailedListener(this)
                .addApi(LocationServices.API)
                .build();
        mGoogleApiClient.connect();
    }
```

## `onConnected()`
This method is called when a connection to the Google API is established. The LocationHelper is called to start the current location requests.

```java
    @Override
    public void onConnected(@Nullable Bundle bundle) {
        initLocation(this,
                mGoogleApiClient);
    }
```

## `onConnectionSuspended()`
This method is called when a connection to the Google API is suspended. It currently does nothing.

```java
    @Override
    public void onConnectionSuspended(int i) {
    }
```

## `onConnectionFailed()`
This method is called when a connection to the Google API has failed. It currently does nothing.

```java
    @Override
    public void onConnectionFailed(@NonNull ConnectionResult connectionResult) {
    }
```

## `onLocationChanged()`
This method is called when the robot's location changes. This updates all the current location variables.

```java
    @Override
    public void onLocationChanged(Location location) {
        currentLocationLat = location.getLatitude();
        currentLocationLng = location.getLongitude();
        currentLocationLatLng = new LatLng(currentLocationLat, currentLocationLng);
    }
```
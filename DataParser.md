This helper class is used to parse the data retrieved from the Google API and returns it to NavigationService as an array list.

<p align="center">
<img src="https://github.com/AGKhalil/Cellphone_Robot/blob/master/wiki_images/myRobot/DataParserFlowchart.png">
</p>
<p align="center">
Figure 1: DataParser flowchart
</p>

## Extensions & Implementations
This class has none.

## Public Variables
Below is a list of the two public variables used in this class.

```java
private static String message;  // Stores the destination location.
private String routesUrl;  // This is the url that gets filed to the API.
```

## Constructor
Constructor used to create an instance of LocationHelper and pass to it the NavigationService context.

```java
    DataParser(String message){
        DataParser.message = message;
    }
```

## Methods
### `retrieveData()`
This method is in charge of creating the url, sending the request to Google Directions API, retrieving the data, parsing it, and converting the data into an array of Location points.

```java
    ArrayList<Location> retrieveData(LatLng origin, String destinationSms) {
        // Getting URL to the Google Directions API.
        String url = getUrl(origin, destinationSms);
        Log.d("onMapClick", url);
        ArrayList<Location> pointsArray;

        // Start downloading json data from Google Directions API.
        try {
            routesUrl = new FetchUrl().execute(url).get();
        } catch (InterruptedException | ExecutionException e) {
            e.printStackTrace();
        }

        // Invokes the thread for parsing the JSON data.
        List<List<HashMap<String, String>>> routesList = null;
        try {
            routesList = new ParserTask().execute(routesUrl).get();
        } catch (InterruptedException | ExecutionException e) {
            e.printStackTrace();
        }

        pointsArray = positionArray(routesList);  // converts routesList to an array
        // of locations.
        return pointsArray;
    }
```
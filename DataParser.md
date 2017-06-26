This class is heavily derived from the following tutorial [Android Tutorial Point](https://www.androidtutorialpoint.com/intermediate/google-maps-draw-path-two-points-using-google-directions-google-map-android-api-v2/).

This helper class is used to parse the data retrieved from the Google API and returns it to NavigationService as an array list.

<p align="center">
<img src="https://github.com/AGKhalil/Cellphone_Robot/blob/master/wiki_images/myRobot/DataParserFlowchart.png">
</p>
<p align="center">
DataParser flowchart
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

## Methods & Classes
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

### `getUrl()`
This method builds the url that gets filed to the Google API. It takes in two parameters, the first is the LatLng of the robot's current location, the second is the string destination.

```java
    private String getUrl(LatLng origin, String dest) {
        // Origin of route
        String str_origin = "origin=" + origin.latitude + "," + origin.longitude;

        // If the SMS destination is composed of multiple words like "Engineering Fountain", this
        // block of code breaks this phrase into separate words and add a "+" sign between
        // each word resulting in "Engineering+Fountain". This is done because the url filed
        // to Google has to be in a certain format.
        String[] encodeDest = dest.split("\\P{L}+");
        StringBuilder str_dest = new StringBuilder("destination=");
        for (String anEncodeDest : encodeDest) {
            str_dest.append(anEncodeDest).append("+");
        }
      
        // This stores the destination as a variable.
        String destination = str_dest.toString();
        Log.i("SmsReceiver", "Destination: " + destination + "; message: " + message);

        // Sensor enabled.
        String sensor = "sensor=false";

        // Building the parameters to the web service.
        String parameters = str_origin + "&" + str_dest + "&" + sensor;

        // Output format.
        String output = "json";

        // Return the url to the web service.
        return "https://maps.googleapis.com/maps/api/directions/" + output + "?" + parameters
                + "&mode=walking";
    }
```

### `downloadUrl()`
This method downloads the data returned from the API as a string.

```java
    private String downloadUrl(String strUrl) throws IOException {
        String data = "";
        InputStream iStream = null;
        HttpURLConnection urlConnection = null;
        try {
            URL url = new URL(strUrl);

            // Creating an http connection to communicate with url.
            urlConnection = (HttpURLConnection) url.openConnection();

            // Connecting to url.
            urlConnection.connect();

            // Reading data from url.
            iStream = urlConnection.getInputStream();

            BufferedReader br = new BufferedReader(new InputStreamReader(iStream));

            StringBuilder sb = new StringBuilder();

            String line;
            while ((line = br.readLine()) != null) {
                sb.append(line);
            }

            data = sb.toString();
            Log.d("downloadUrl", data);
            br.close();

        } catch (Exception e) {
            Log.d("Exception", e.toString());
        } finally {
            assert iStream != null;
            iStream.close();
            urlConnection.disconnect();
        }
        return data;
    }
```

### `parse()`
Receives a JSONObject and returns a list of lists containing latitude and longitude.

```java
    private List<List<HashMap<String,String>>> parse(JSONObject jObject){

        List<List<HashMap<String, String>>> routes = new ArrayList<>() ;
        JSONArray jRoutes;
        JSONArray jLegs;
        JSONArray jSteps;

        try {

            jRoutes = jObject.getJSONArray("routes");

            /* Traversing all routes */
            for(int i=0;i<jRoutes.length();i++){
                jLegs = ( (JSONObject)jRoutes.get(i)).getJSONArray("legs");
                List<HashMap<String, String>> path = new ArrayList<>();

                /* Traversing all legs */
                for(int j=0;j<jLegs.length();j++){
                    jSteps = ( (JSONObject)jLegs.get(j)).getJSONArray("steps");

                    /* Traversing all steps */
                    for(int k=0;k<jSteps.length();k++){
                        String polyline;
                        polyline = (String)((JSONObject)((JSONObject)jSteps.get(k)).get("polyline"))
                                .get("points");
                        List<LatLng> list = decodePoly(polyline);

                        /* Traversing all points */
                        for(int l=0;l<list.size();l++){
                            HashMap<String, String> hm = new HashMap<>();
                            hm.put("lat", Double.toString((list.get(l)).latitude) );
                            hm.put("lng", Double.toString((list.get(l)).longitude) );
                            path.add(hm);
                        }
                    }
                    routes.add(path);
                }
            }
        } catch (JSONException e) {
            e.printStackTrace();
        }catch (Exception ignored){
        }
        return routes;
    }
```

### `decodePoly()`
Method to decode poly-line points.

```java
    private List<LatLng> decodePoly(String encoded) {

        List<LatLng> poly = new ArrayList<>();
        int index = 0, len = encoded.length();
        int lat = 0, lng = 0;

        while (index < len) {
            int b, shift = 0, result = 0;
            do {
                b = encoded.charAt(index++) - 63;
                result |= (b & 0x1f) << shift;
                shift += 5;
            } while (b >= 0x20);
            int dlat = ((result & 1) != 0 ? ~(result >> 1) : (result >> 1));
            lat += dlat;

            shift = 0;
            result = 0;
            do {
                b = encoded.charAt(index++) - 63;
                result |= (b & 0x1f) << shift;
                shift += 5;
            } while (b >= 0x20);
            int dlng = ((result & 1) != 0 ? ~(result >> 1) : (result >> 1));
            lng += dlng;

            LatLng p = new LatLng((((double) lat / 1E5)),
                    (((double) lng / 1E5)));
            poly.add(p);
        }

        return poly;
    }
```

### `positionArray()`
This method converts a List<List<HashMap<String, String>>> into an ArrayList<Location>.

```java
    private ArrayList<Location> positionArray(List<List<HashMap<String, String>>> routesList) {

        ArrayList<Location> points = null;

        // Traversing through all the routes
        for (int i = 0; i < routesList.size(); i++) {
            points = new ArrayList<>();

            // Fetching i-th route
            List<HashMap<String, String>> path = routesList.get(i);

            // Fetching all the points in i-th route
            for (int j = 0; j < path.size(); j++) {
                HashMap<String, String> point = path.get(j);

                double lat = Double.parseDouble(point.get("lat"));
                double lng = Double.parseDouble(point.get("lng"));
                Location position = new Location(LocationManager.GPS_PROVIDER);
                position.setLatitude(lat);
                position.setLongitude(lng);

                points.add(position);
            }
        }
        return points;
    }
```

### FetchUrl
This class Fetches data from url passed. It runs in the background as an AsyncTask. After the data is retrieved, this class starts another background class called ParserTask, which parses the data.

```java
    private class FetchUrl extends AsyncTask<String, Void, String> {

        @Override
        protected String doInBackground(String... url) {

            // For storing data from web service.
            String data = "";

            try {
                // Fetching the data from web service.
                data = downloadUrl(url[0]);
                Log.d("Background Task data", data);
            } catch (Exception e) {
                Log.d("Background Task", e.toString());
            }
            return data;
        }

        @Override
        protected void onPostExecute(String result) {
            super.onPostExecute(result);

            ParserTask parserTask = new ParserTask();

            // Invokes the thread for parsing the JSON data.
            parserTask.execute(result);

        }
    }
```

### ParserTask
A class to parse the Google Directions in JSON format. This occurs in the background.

```java
    private class ParserTask extends AsyncTask<String, Integer,
            List<List<HashMap<String, String>>>> {

        // Parsing the data in non-ui thread.
        @Override
        protected List<List<HashMap<String, String>>> doInBackground(String... jsonData) {

            JSONObject jObject;
            List<List<HashMap<String, String>>> routes = null;

            try {
                jObject = new JSONObject(jsonData[0]);
                Log.d("ParserTask", jsonData[0]);
                Log.d("ParserTask", toString());

                // Starts parsing data
                routes = parse(jObject);
                Log.d("ParserTask", "Executing routes");
                Log.d("ParserTask", routes.toString());

            } catch (Exception e) {
                Log.d("ParserTask", e.toString());
                e.printStackTrace();
            }
            return routes;
        }

        // Executes in UI thread, after the parsing process.
        @Override
        protected void onPostExecute(List<List<HashMap<String, String>>> result) {
            ArrayList<LatLng> points;

            // Traversing through all the routes.
            for (int i = 0; i < result.size(); i++) {
                points = new ArrayList<>();

                // Fetching i-th route.
                List<HashMap<String, String>> path = result.get(i);

                // Fetching all the points in i-th route.
                for (int j = 0; j < path.size(); j++) {
                    HashMap<String, String> point = path.get(j);

                    double lat = Double.parseDouble(point.get("lat"));
                    double lng = Double.parseDouble(point.get("lng"));
                    LatLng position = new LatLng(lat, lng);

                    points.add(position);
                }

                Log.d("onPostExecute", "onPostExecute lineoptions decoded");

            }
        }
    }
```
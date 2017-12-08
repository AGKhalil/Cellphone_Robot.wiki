This activity class is in charge of taking a picture and uploading it to Twitter. This activity extends [`AppCpmpatActivity`](https://developer.android.com/reference/android/support/v7/app/AppCompatActivity.html) for basic layout functionality and implements [`CameraFragmentResultListener`](https://github.com/florent37/CameraFragment/blob/master/camerafragment/src/main/java/com/github/florent37/camerafragment/listeners/CameraFragmentResultListener.java), which enables the image taking process.

#### `onCreate`
Here the activity's layout is inflated and the camera fragment is initialized. Afterwards, by a delay of 3 seconds, the `takeAPicture()` method is called upon to take the image.

#### `takeAPicture()`
This method uses the camera fragment to obtain an image. The image is saved to file.

#### `onPhotoTaken(byte[] bytes, String filePath)`
This is a method implemented by `CameraFragmentResultListener`, it is called immediately once a picture is captured on a camera fragment. This method calls `postToTwitter()` and sends to it the image's file path. Furthermore, this method creates an intent for `CentralHub` and starts it after a delay of 3 seconds. The delay allows the app enough time to upload the image prior to returning to the app's main activity.
- Parameters:
    - `byte[] bytes`: this contains the image information.
    - `String filepath`: this contains the image's file address and is sent to `postToTwitter()`.

#### `public void onVideoRecorded(String filePath)`
A similar function to `onPhotoTaken()`, although only triggered when a video is recorded. This method is not used in this project scope, but is present due to the `CameraFragmentResultListener` implementation.

#### `postToTwitter(String filePath)`
This method posts an image to Twitter coupled with a caption. The process of uploading the image is done asynchronously in `doInBackground()`.
- Parameters:
    - `String filePath`: the image's file address for retrieval. 
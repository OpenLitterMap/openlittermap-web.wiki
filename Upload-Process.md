# Upload Process (`PhotosController@store`)
## A logged in user uploads a picture

* Request Verification
- The file should be an image

* Upload request is logged on the photos channel

* Extra Verification
- We extract the EXIF data and check it for GPS keys.
  - If no GPS keys are found, a 500 error is thrown and the process is aborted.

* We check all of the users uploads and make sure the photo was not already uploaded.
- We do this by checking the `dateTime` stamp the image was taken at.
- The user will get an error if they try to upload the same photo twice.

* The user's `has_uploaded` field becomes `true`.
* The photo is resized to 500 x 500 dimensions.
* The photo is stored in a filesystem according to its creation date: year/month/day/fileHashName.jpg.
  * AWS S3 on production, DigitalOcean buckets on staging, and `public/local-uploads/` on development/testing environments.
* Location data is extracted from the photo using http://locationiq.org/.
  * Country, State, and City objects are created if they don't exist, using data from the uploaded photo. If no proper location data can be extracted, we return "error locations", such as a city with the name "error_city".
  * If a new location is created, we fire these events: `NewCountryAdded`, `NewStateAdded`, and `NewCityAdded`.
* The photo model is persisted on the database with all the above data.
* User XP and `total_images` value are incremented by 1.
* We fire `ImageUploaded` and `IncrementPhotoMonth` events.

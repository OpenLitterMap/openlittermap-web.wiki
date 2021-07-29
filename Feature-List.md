# Sign in / Sign up
...
# Photo Uploading (`PhotosController`)
## A logged in user uploads a picture
A few things happen when a user uploads a photo:
* The uploaded file is validated, it should be an image, and it should contain location data (use geoimgr.com for testing/development).
* The user gets an error/notification if they try to upload the same photo twice.
* Upload request is logged on the photos channel.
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

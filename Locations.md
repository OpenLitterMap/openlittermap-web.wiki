## Types of Locations

At OLM, we currently have 3 types of Locations

Countries, States, and Cities.

For example, USA is a Country, that has 50 States, and each State has many Cities (this includes towns, villages, and more).

We use the terms "State and City" loosely to describe the nested regions inside a Country.

For example, Ireland is a Country, that has 32 Counties, which are called States in OLM.
Hopefully we will get to have more advanced location relationships and naming conventions in the future but for now this is how it works.

Locations are added to OLM dynamically during photo upload.
If you are the first to upload a new photo from a location that does not exist on OLM, you will create that location and add it to our database.

In your privacy settings, you can control if you want your Name or Username to appear in the "Created By" section for any Locations you created.

## How Creating Locations Works:

When a user uploads a photo, we send its coordinates to OpenStreetMap to get the address values.

For example, the most recently uploaded photo has the coordinates 52.5871315, 1.0623470277778

If you send these coordinates to OSM and check for its address, you will get something like this back:

```
{"road":"Wicklewood Road","hamlet":"Kimberley","village":"Wicklewood","city":"South Norfolk","county":"Norfolk","state":"England","postcode":"NR18 9QE","country":"United Kingdom","country_code":"gb"}
```

The first thing we do is check for the `country_code` in our `countries` database table.

If the `gb` code does not exist, we can create the `country` which in this example is the United Kingdom.
If the `gb` code is found, we can select the Country and add data to it.

We then repeat the process and check for States and Cities.

This methodology works for Countries, its not great for States and Cities, but it works for now and will be updated in time.
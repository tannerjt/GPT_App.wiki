#Instructions for adding new study area

Currently, this application is setup for a single study area: Kings Mountain in South Carolina.  To change the study are of the application, follow these steps:

1. Publish boundary of new study area to ArcGIS Server as a dynamic map service.
1. Update the python [geoprocessing script here](https://github.com/tannerjt/GPT_App/blob/master/documentation/create_raster_json.py#L18-L29) with the location of the analysis layers for that study area.
1. Push geoprocessing service to ArcGIS Server
1. Change the [configuration object in the application](https://github.com/tannerjt/GPT_App/blob/master/js/main.js#L1-L8) to point to the new services.

Once these are updated, the application will now work for the new study area.  To support multiple study areas the single app, I suggest adding a dropdown to select a study area and making the config object an array of study area confis.
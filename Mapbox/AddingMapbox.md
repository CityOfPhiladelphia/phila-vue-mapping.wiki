### [Back to phila-vue-mapping wiki Home](https://github.com/CityOfPhiladelphia/phila-vue-mapping/wiki)
### [Back to Mapboard Map Panel wiki](https://github.com/CityOfPhiladelphia/mapboard/wiki/Mapboard-Map-Panel)

### Adding Mapbox GL JS Components

From the [Mapbox GJ JS site](https://docs.mapbox.com/mapbox-gl-js/api/):

"Mapbox GL JS is a JavaScript library that uses WebGL to render interactive maps from [vector tiles](https://docs.mapbox.com/help/glossary/vector-tiles) and [Mapbox styles](https://docs.mapbox.com/help/glossary/vector-tiles/)."

So the biggest reason to move to it would be for future proofing our webmapping system to be ready as the City of Philadelphia moves toward use of vector tiles.  This has certainly begun, as Streets worked with ESRI to create [this service](https://tiles.arcgis.com/tiles/fLeGjb7u4uXqeF9q/arcgis/rest/services/PVL_Original/VectorTileServer/) for [StreetSmartPHL](https://streetsmartphl.phila.gov/), only to find that Layerboard was not prepared for working with vector tiles yet.

![](https://mapboard-images.s3.amazonaws.com/phila-vue-mapping/MapboxDevelopment/vector-tile-error.JPG)

An example site for development has been set up [here](http://mapbox-development.s3-website-us-west-1.amazonaws.com/).

An article about improved performance - http://kuanbutts.com/2019/08/31/mbgl-vs-leaflet/

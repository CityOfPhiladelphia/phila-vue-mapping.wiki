### [Back to phila-vue-mapping wiki Home](https://github.com/CityOfPhiladelphia/phila-vue-mapping/wiki)

### Adding Mapbox GL JS Components

From the [Mapbox GJ JS site](https://docs.mapbox.com/mapbox-gl-js/api/):

"Mapbox GL JS is a JavaScript library that uses WebGL to render interactive maps from [vector tiles](https://docs.mapbox.com/help/glossary/vector-tiles) and [Mapbox styles](https://docs.mapbox.com/help/glossary/vector-tiles/)."

So the biggest reason to move to it would be for future proofing our webmapping system to be ready as the City of Philadelphia moves toward use of [vector tiles](https://github.com/CityOfPhiladelphia/phila-vue-mapping/wiki/VectorTiles).  Here is an article about improved performance for vector tiles - http://kuanbutts.com/2019/08/31/mbgl-vs-leaflet/

An example site for development has been set up [here](http://mapbox-development.s3-website-us-west-1.amazonaws.com/) (see in [github](https://github.com/CityOfPhiladelphia/mapbox-development)).

As of this writing, it proves that the City of Philadelphia's raster tiles from ArcGIS Online work in Mapbox (and do not require a plugin like ESRI-Leaflet, the way Leaflet requires a plugin just to use ESRI raster tiles).

Mapbox' info on raster tiles is [here](https://docs.mapbox.com/mapbox-gl-js/example/map-tiles/).

![](https://mapboard-images.s3.amazonaws.com/phila-vue-mapping/MapboxDevelopment/mapbox-development-site.JPG)

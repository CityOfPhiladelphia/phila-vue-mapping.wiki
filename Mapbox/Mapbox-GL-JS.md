### [Back to phila-vue-mapping wiki Home](https://github.com/CityOfPhiladelphia/phila-vue-mapping/wiki)

### Adding Mapbox GL JS Components

From the [Mapbox GJ JS site](https://docs.mapbox.com/mapbox-gl-js/api/):

"Mapbox GL JS is a JavaScript library that uses WebGL to render interactive maps from [vector tiles](https://docs.mapbox.com/help/glossary/vector-tiles) and [Mapbox styles](https://docs.mapbox.com/help/glossary/vector-tiles/)."

### Reasons to Use Mapbox GL JS

1. Future proofing the City of Philadelphia's webmapping system to be ready as the City of Philadelphia moves toward use of [vector tiles](https://github.com/CityOfPhiladelphia/phila-vue-mapping/wiki/VectorTiles).  Here is an article about improved performance for vector tiles - http://kuanbutts.com/2019/08/31/mbgl-vs-leaflet/.

2. Reduce reliance on externally developed *leaflet* plugins (which using Leaflet requires), which often have to be [forked](https://github.com/CityOfPhiladelphia/phila-vue-mapping/wiki/ForkedDependencies).

    Note, we might end up increasing reliance on *mapbox gl* plugins, like [mapbox-gl-draw](https://github.com/mapbox/mapbox-gl-draw), but plugins like this are not actually externally developed, and that one is extremely up to date.

3. Things WebGL allows, like tilting the map.

![](https://mapboard-images.s3.amazonaws.com/phila-vue-mapping/MapboxDevelopment/mapbox-development-site-down.JPG)
![](https://mapboard-images.s3.amazonaws.com/phila-vue-mapping/MapboxDevelopment/mapbox-development-site-tilt.JPG)

### Example

An example site for development has been set up [here](http://mapbox-development.s3-website-us-west-1.amazonaws.com/) (see in [github](https://github.com/CityOfPhiladelphia/mapbox-development)).

As of this writing, it simply proves that the City of Philadelphia's raster tiles from ArcGIS Online work in Mapbox (and do not require a plugin like ESRI-Leaflet, the way Leaflet requires a plugin just to use ESRI raster tiles).

Mapbox' info on raster tiles is [here](https://docs.mapbox.com/mapbox-gl-js/example/map-tiles/).

![](https://mapboard-images.s3.amazonaws.com/phila-vue-mapping/MapboxDevelopment/mapbox-development-site.JPG)

### Potential Strategy for using Mapbox GL JS

1. A set of components could be added to phila-vue-mapping which would not *replace* the leaflet components outright.  A very preliminary [MbMap.vue file](https://github.com/CityOfPhiladelphia/phila-vue-mapping/blob/mapbox-test/src/mapbox/MbMap.vue) has been created.  Components corresponding for many Mapbox GL JS elements would be created, as was done for Leaflet.

2. Substitutes for these [Forked Dependencies](https://github.com/CityOfPhiladelphia/phila-vue-mapping/wiki/ForkedDependencies), used by mapboard, should be prioritized:

|plugin|mapbox gl substitute|
|---|---|
|[leaflet-vector-icon](https://github.com/CityOfPhiladelphia/phila-vue-mapping/wiki/leaflet-vector-icon)|[icon example](https://docs.mapbox.com/mapbox-gl-js/example/add-image/), [generated icon example](https://docs.mapbox.com/mapbox-gl-js/example/add-image-generated/)|
|[leaflet-measure](https://github.com/CityOfPhiladelphia/phila-vue-mapping/wiki/leaflet-measure)|[measure distances example](https://docs.mapbox.com/mapbox-gl-js/example/measure/)|

3. As the components and plugin substitutes are tested and mature, a branch of [mapboard](https://github.com/CityOfPhiladelphia/mapboard) could include a mapbox gl map instead of a leaflet map.

4. Branches of [pinboard](https://github.com/CityOfPhiladelphia/pinboard) and [viewerboard](https://github.com/CityOfPhiladelphia/viewerboard) could do the same.

5. [Property Data Explorer](https://github.com/CityOfPhiladelphia/property-data-explorer) could be transitioned to mapbox if the following plugin was replaced:

|plugin|mapbox gl substitute|
|---|---|
|[SDLeafletDraw](https://github.com/CityOfPhiladelphia/phila-vue-mapping/wiki/sdleafletdraw)|[mapbox-gl-draw](https://github.com/mapbox/mapbox-gl-draw), [show drawn polygon example](https://docs.mapbox.com/mapbox-gl-js/example/mapbox-gl-draw/)|

6. [layerboard](https://github.com/CityOfPhiladelphia/layerboard) using a mapbox map would be the hardest, as a ton of work was already put into making the forked plugins [L.esri.WebMap](https://github.com/CityOfPhiladelphia/phila-vue-mapping/wiki/l-esri-webmap), some of its dependencies, and [esri-leaflet-legend](https://github.com/CityOfPhiladelphia/phila-vue-mapping/wiki/esri-leaflet-legend) work for us.

7. It may be possible to leave the frameworks the option of continuing to work with leaflet maps, which they work with mapbox gl maps - which kind of mapping tech could maybe be a parameter that a use puts in.

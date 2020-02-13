### [Back to phila-vue-mapping wiki Home](https://github.com/CityOfPhiladelphia/phila-vue-mapping/wiki)

## Vector tiles

phila-vue-mapping (and therefore, mapboard, layerboard, or any other framework) does not handle Vector Tiles yet.

According to [Mapbox's page on vector tiles](https://docs.mapbox.com/help/glossary/vector-tiles/):

"A vector tile is a lightweight data format for storing geospatial vector data, such as points, lines, and polygons. Vector tiles are used to create Mapbox [vector tilesets](https://docs.mapbox.com/help/glossary/tileset/#vector-tilesets)."

According to the Mapbox page on [vector tilesets](https://docs.mapbox.com/help/glossary/tileset/#vector-tilesets):

"Vector tilesets are the vector data equivalent of raster tilesets. Instead of storing raster data in the form of pixels, vector tilesets store vector data in the form of points, lines, and polygons as vector tiles."

The format was adopted by ESRI, which describes them [here](https://enterprise.arcgis.com/en/portal/latest/use/publish-vector-tiles.htm), like this:

"Vector tile layers reference a set of cached vectors and the information for rendering the vectors. Data in vector tile layers is stored in individual layers containing geometry, attributes, and styles. Styling information is stored separately from the tile geometry and attributes, and more than one style can be defined. This means that one set of vector tiles may be styled numerous ways without having to generate a new cache for each style. This saves space and speeds up the process for creating new map styles."

So you can now create a set of vector tiles using Mapbox or ArcGIS Pro.

Handling vector tiles in phila-vue-mapping is needed, as the Streets Dept. worked with ESRI to create [this service](https://tiles.arcgis.com/tiles/fLeGjb7u4uXqeF9q/arcgis/rest/services/PVL_Original/VectorTileServer/) for [StreetSmartPHL](https://streetsmartphl.phila.gov/), only to find that Layerboard was not prepared for working with vector tiles yet.

![](https://mapboard-images.s3.amazonaws.com/phila-vue-mapping/MapboxDevelopment/vector-tile-error.JPG)

## Options for handling Vector Tiles in a web map

### Leaflet

Using the plugin [Leaflet.VectorGrid](https://www.npmjs.com/package/leaflet.vectorgrid), this [example site](http://leaflet-vector-tile-development.s3-website-us-east-1.amazonaws.com/) (see in [github](https://github.com/CityOfPhiladelphia/leaflet-vector-tile-development)) was set up to prove that Leaflet can handle vector tiles.

Note, the Leaflet.VectorGrid plugin was recommended by the [official Leaflet plugins page](https://leafletjs.com/plugins.html).

![](https://mapboard-images.s3.amazonaws.com/phila-vue-mapping/VectorTiles/leaflet-page.JPG)

It seems to be fairly currently worked on in [github](https://github.com/Leaflet/Leaflet.VectorGrid) (last commit was Nov 29, 2019), but not frequently worked on.

No styling originally went into the site, leaving it looking like this:

![](https://mapboard-images.s3.amazonaws.com/phila-vue-mapping/VectorTiles/vector-tiles.JPG)

### Mapbox GL JS

Information about developing mapbox gl js components in phila-vue-mapping is [here](https://github.com/CityOfPhiladelphia/phila-vue-mapping/wiki/Mapbox-GL-JS).

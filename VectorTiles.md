### [Back to phila-vue-mapping wiki Home](https://github.com/CityOfPhiladelphia/phila-vue-mapping/wiki)

## Vector tiles

According to [Mapbox's page on vector tiles](https://docs.mapbox.com/help/glossary/vector-tiles/):

    "A vector tile is a lightweight data format for storing geospatial vector data, such as points, lines, and polygons."

Handling vector tiles is needed, as Streets has worked with ESRI to create [this service](https://tiles.arcgis.com/tiles/fLeGjb7u4uXqeF9q/arcgis/rest/services/PVL_Original/VectorTileServer/) for [StreetSmartPHL](https://streetsmartphl.phila.gov/), only to find that Layerboard was not prepared for working with vector tiles yet.

![](https://mapboard-images.s3.amazonaws.com/phila-vue-mapping/MapboxDevelopment/vector-tile-error.JPG)

Using the plugin [Leaflet.VectorGrid](https://www.npmjs.com/package/leaflet.vectorgrid), this [example site](http://leaflet-vector-tile-development.s3-website-us-east-1.amazonaws.com/) was set up to prove that Leaflet can handle vector tiles.

No styling originally went into the site, leaving it looking like this:

![](https://mapboard-images.s3.amazonaws.com/phila-vue-mapping/VectorTiles/vector-tiles.JPG)

Using

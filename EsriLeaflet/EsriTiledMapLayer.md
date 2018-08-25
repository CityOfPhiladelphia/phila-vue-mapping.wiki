### [Back To Home](https://github.com/CityOfPhiladelphia/phila-vue-mapping/wiki)

### Leaflet/EsriTiledMapLayer
![](https://s3.amazonaws.com/mapboard-images/Leaflet/Map.JPG)

Example:

    <!-- basemaps -->
    <esri-tiled-map-layer v-for="(basemap, key) in this.$config.map.basemaps"
                          v-if="activeBasemap === key"
                          :key="key"
                          :url="basemap.url"
                          :max-zoom="basemap.maxZoom"
                          :attribution="basemap.attribution"
    />

    <!-- basemap labels and parcels outlines -->
    <esri-tiled-map-layer v-for="(tiledLayer, key) in this.$config.map.tiledLayers"
                          v-if="tiledLayers.includes(key)"
                          :key="key"
                          :url="tiledLayer.url"
                          :zIndex="tiledLayer.zIndex"
                          :attribution="tiledLayer.attribution"
    />

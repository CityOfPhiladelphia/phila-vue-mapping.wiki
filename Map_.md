### [Back to phila-vue-mapping wiki Home](https://github.com/CityOfPhiladelphia/phila-vue-mapping/wiki)
### [Back to Mapboard Map Panel wiki](https://github.com/CityOfPhiladelphia/mapboard/wiki/Mapboard-Map-Panel)

### Leaflet/Map

The CircleMarker component wraps a [leaflet Map](https://leafletjs.com/reference-1.3.4.html#map)
with the Vue framework.

![](https://s3.amazonaws.com/mapboard-images/Leaflet/Map.JPG)

The props that can be passed to a Map are:
* center
* zoom
* zoomControlPosition
* minZoom
* maxZoom

### In a Vue template

In a Vue template, Map could be included as follows:

    <map_ :class="{ 'mb-map-with-widget': this.$store.state.cyclomedia.active || this.$store.state.pictometry.active }"
          id="map-tag"
          :center="this.$store.state.map.center"
          :zoom="this.$store.state.map.zoom"
          @l-click="handleMapClick"
          @l-moveend="handleMapMove"
          zoom-control-position="bottomright"
          :min-zoom="this.$config.map.minZoom"
          :max-zoom="this.$config.map.maxZoom"
    >

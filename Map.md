### [Back To Home](https://github.com/CityOfPhiladelphia/phila-vue-mapping/wiki)

### Leaflet/Map
![](https://s3.amazonaws.com/mapboard-images/Leaflet/Map.JPG)

Example:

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

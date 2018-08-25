### [Back To Home](https://github.com/CityOfPhiladelphia/phila-vue-mapping/wiki)

### LegendControl
![](https://s3.amazonaws.com/mapboard-images/MapPanel/LocationControl_02.JPG)

Example:

    <!-- location control -->
    <div v-once>
      <location-control v-once
                        v-if="this.geolocationEnabled"
                        :position="'bottomright'"
      />
    </div>

    <!-- location marker -->
    <circle-marker v-if="this.$store.state.map.location.lat != null"
                   :latlng="this.locationMarker.latlng"
                   :radius="this.locationMarker.radius"
                   :fillColor="this.locationMarker.fillColor"
                   :color="this.locationMarker.color"
                   :weight="this.locationMarker.weight"
                   :opacity="this.locationMarker.opacity"
                   :fillOpacity="this.locationMarker.fillOpacity"
                   :key="Math.random()"
    />

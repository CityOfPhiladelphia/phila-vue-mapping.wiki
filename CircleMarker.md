### [Back To Home](https://github.com/CityOfPhiladelphia/phila-vue-mapping/wiki)

### CircleMarker
![](https://s3.amazonaws.com/mapboard-images/MapPanel/CircleMarker.JPG)

Example:

    <circle-marker v-for="circleMarker in circleMarkers"
                   @l-mouseover="handleMarkerMouseover"
                   @l-click="handleMarkerClick"
                   @l-mouseout="handleMarkerMouseout"
                   :latlng="circleMarker.latlng"
                   :radius="circleMarker.radius"
                   :fillColor="circleMarker.fillColor"
                   :color="circleMarker.color"
                   :weight="circleMarker.weight"
                   :opacity="circleMarker.opacity"
                   :fillOpacity="circleMarker.fillOpacity"
                   :key="Math.random()"
                   :data="{
                     featureId: circleMarker.featureId,
                     tableId: circleMarker.tableId
                   }"
    />

### [Back To Home](https://github.com/CityOfPhiladelphia/phila-vue-mapping/wiki)

### VectorMarker
![](https://s3.amazonaws.com/mapboard-images/MapPanel/VectorMarker.JPG)

Example:

    <vector-marker v-for="(marker, index) in markers"
                   :latlng="marker.latlng"
                   :key="marker.key"
                   :markerColor="marker.color"
    />

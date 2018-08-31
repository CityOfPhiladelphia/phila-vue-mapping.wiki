### [Back to phila-vue-mapping wiki Home](https://github.com/CityOfPhiladelphia/phila-vue-mapping/wiki)
### [Back to Mapboard Map Panel wiki](https://github.com/CityOfPhiladelphia/mapboard/wiki/Mapboard-Map-Panel)

### VectorMarker
![](https://s3.amazonaws.com/mapboard-images/MapPanel/VectorMarker.JPG)

### In a Vue template

    <vector-marker v-for="(marker, index) in markers"
                   :latlng="marker.latlng"
                   :key="marker.key"
                   :markerColor="marker.color"
    />

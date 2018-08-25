### [Back To Home](https://github.com/CityOfPhiladelphia/phila-vue-mapping/wiki)

### Cyclomedia/SvgViewConeMarker
![](https://s3.amazonaws.com/mapboard-images/Cyclomedia/SvgViewConeMarker.JPG)

Example:

    <!-- marker using custom code extending icons - https://github.com/iatkin/leaflet-svgicon -->
    <svg-view-cone-marker v-if="this.cyclomediaActive"
                          :latlng="cycloLatlng"
                          :rotationAngle="cycloRotationAngle"
                          :hFov="cycloHFov"
    />

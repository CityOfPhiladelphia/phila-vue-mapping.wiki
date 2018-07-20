### [Back To Home](https://github.com/CityOfPhiladelphia/phila-vue-mapping/wiki)

### BasemapToggleControl
![](https://s3.amazonaws.com/mapboard-images/Cyclomedia/SvgViewConeMarker.JPG)

Example:

    <!-- marker using a png and ablility to rotate it -->
    <png-marker v-if="this.cyclomediaActive"
                :icon="'../../src/assets/camera.png'"
                :latlng="cycloLatlng"
                :rotationAngle="cycloRotationAngle"
    />

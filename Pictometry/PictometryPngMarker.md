### [Back To Home](https://github.com/CityOfPhiladelphia/phila-vue-mapping/wiki)

### Pictometry/PngMarker
![](https://s3.amazonaws.com/mapboard-images/Pictometry/PictometryPngAndViewCone.JPG)

Example:

    <png-marker v-if="this.cyclomediaActive && this.pictometryActive"
                :latlng="cycloLatlng"
                :icon="'camera2.png'"
                :height="20"
                :width="30"
                :offsetX="-2"
                :offsetY="-2"
    />

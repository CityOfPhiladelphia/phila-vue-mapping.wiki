### [Back To Home](https://github.com/CityOfPhiladelphia/phila-vue-mapping/wiki)

### Pictometry/ViewCone
![](https://s3.amazonaws.com/mapboard-images/Pictometry/PictometryPngAndViewCone.JPG)

Example:

    <view-cone v-if="this.cyclomediaActive && this.pictometryActive"
               :latlng="cycloLatlng"
               :rotationAngle="cycloRotationAngle"
               :hFov="cycloHFov"
    />

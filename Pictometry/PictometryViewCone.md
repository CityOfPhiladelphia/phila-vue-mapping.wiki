### [Back to phila-vue-mapping wiki Home](https://github.com/CityOfPhiladelphia/phila-vue-mapping/wiki)
### [Back to Mapboard Map Panel wiki](https://github.com/CityOfPhiladelphia/mapboard/wiki/Mapboard-Map-Panel)

### Pictometry/ViewCone
![](https://s3.amazonaws.com/mapboard-images/Pictometry/PictometryPngAndViewCone.JPG)

### In a Vue template

    <view-cone v-if="this.cyclomediaActive && this.pictometryActive"
               :latlng="cycloLatlng"
               :rotationAngle="cycloRotationAngle"
               :hFov="cycloHFov"
    />

### In a Mapboard config file

    pictometry: {
      enabled: true,
    },

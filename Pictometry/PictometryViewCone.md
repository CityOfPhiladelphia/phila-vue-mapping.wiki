### [Back to phila-vue-mapping wiki Home](https://github.com/CityOfPhiladelphia/phila-vue-mapping/wiki)
### [Back to Mapboard Map Panel wiki](https://github.com/CityOfPhiladelphia/mapboard/wiki/Mapboard-Map-Panel)

### Pictometry/ViewCone
![](https://s3.amazonaws.com/mapboard-images/Pictometry/PictometryPngAndViewCone.JPG)

### In a Vue template

    <pictometry-widget v-if="this.shouldLoadPictometryWidget"
                       slot="pictWidget"
                       v-show="pictometryActive"
                       :apiKey="this.ak"
                       :secretKey="this.sk"
    >
      <view-cone v-if="this.cyclomediaActive && this.pictometryActive"
                 :latlng="cycloLatlng"
                 :rotationAngle="cycloRotationAngle"
                 :hFov="cycloHFov"
      />
    </pictometry-widget>

### In a Mapboard config file

    pictometry: {
      enabled: true,
    },

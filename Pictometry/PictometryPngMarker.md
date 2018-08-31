### [Back to phila-vue-mapping wiki Home](https://github.com/CityOfPhiladelphia/phila-vue-mapping/wiki)
### [Back to Mapboard Map Panel wiki](https://github.com/CityOfPhiladelphia/mapboard/wiki/Mapboard-Map-Panel)

### Pictometry/PngMarker
![](https://s3.amazonaws.com/mapboard-images/Pictometry/PictometryPngAndViewCone.JPG)

### In a Vue template

    <pictometry-widget v-if="this.shouldLoadPictometryWidget"
                       slot="pictWidget"
                       v-show="pictometryActive"
                       :apiKey="this.ak"
                       :secretKey="this.sk"
    >
      <png-marker v-if="this.cyclomediaActive && this.pictometryActive"
                  :latlng="cycloLatlng"
                  :icon="'camera2.png'"
                  :height="20"
                  :width="30"
                  :offsetX="-2"
                  :offsetY="-2"
      />
    </pictometry-widget>

### In a Mapboard config file

    pictometry: {
      enabled: true,
    },

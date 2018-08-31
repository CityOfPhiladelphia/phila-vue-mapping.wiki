### [Back to phila-vue-mapping wiki Home](https://github.com/CityOfPhiladelphia/phila-vue-mapping/wiki)
### [Back to Mapboard Map Panel wiki](https://github.com/CityOfPhiladelphia/mapboard/wiki/Mapboard-Map-Panel)

### Cyclomedia/SvgViewConeMarker
![](https://s3.amazonaws.com/mapboard-images/Cyclomedia/SvgViewConeMarker.JPG)

### In a Vue template

    <!-- marker using custom code extending icons - https://github.com/iatkin/leaflet-svgicon -->
    <svg-view-cone-marker v-if="this.cyclomediaActive"
                          :latlng="cycloLatlng"
                          :rotationAngle="cycloRotationAngle"
                          :hFov="cycloHFov"
    />

### In a Mapboard config file

    cyclomedia: {
      enabled: true,
      measurementAllowed: false,
      popoutAble: true,
    },

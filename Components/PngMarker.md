### [Back to phila-vue-mapping wiki Home](https://github.com/CityOfPhiladelphia/phila-vue-mapping/wiki)
### [Back to Mapboard Map Panel wiki](https://github.com/CityOfPhiladelphia/mapboard/wiki/Mapboard-Map-Panel)

### PngMarker

Note: This page is for documenting phila-vue-mapping's components/PngMarker.vue, which is for adding a PngMarker to a leaflet map.

There is also [PictometryPngMarker](https://github.com/CityOfPhiladelphia/phila-vue-mapping/wiki/PictometryPngMarker), for adding a PngMarker to a pictometry widget.

![](https://s3.amazonaws.com/mapboard-images/Cyclomedia/SvgViewConeMarker.JPG)

### In a Vue template

The `<png-marker>` tag is put inside a `<map_>` tag:

    <map_>
      ...
      <!-- marker using a png and ablility to rotate it -->
      <png-marker v-if="this.cyclomediaActive"
                  :icon="'images/camera.png'"
                  :latlng="cycloLatlng"
                  :rotationAngle="cycloRotationAngle"
      />
      ...
    </map_>

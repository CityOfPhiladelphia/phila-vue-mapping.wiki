### [Back to phila-vue-mapping wiki Home](https://github.com/CityOfPhiladelphia/phila-vue-mapping/wiki)
### [Back to Mapboard Map Panel wiki](https://github.com/CityOfPhiladelphia/mapboard/wiki/Mapboard-Map-Panel)

### BasemapToggleControl

A BasemapToggleControl is a custom widget that can be added to a Leaflet map.

![](https://s3.amazonaws.com/mapboard-images/MapPanel/BasemapToggleControl_01.JPG)
![](https://s3.amazonaws.com/mapboard-images/MapPanel/BasemapToggleControl_03.JPG)

The props that can be passed to a phila-vue-mapping AddressInput are:
* position

### In a Vue template

In a Vue template, BasemapToggleControl could be included as follows:

    <div v-once>
      <basemap-toggle-control v-if="shouldShowImageryToggle"
                              v-once
                              :position="'topright'"
      />
    </div>

### In a Mapboard config file

If using Mapboard, the BasemapToggleControl is automatically included on the map if you include any layers of type "imagery".  You can cancel that with the following code in your config:

    imagery: {
      enabled: false
    },

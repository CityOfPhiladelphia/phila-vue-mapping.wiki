### [Back to phila-vue-mapping wiki Home](https://github.com/CityOfPhiladelphia/phila-vue-mapping/wiki)
### [Back to Mapboard Map Panel wiki](https://github.com/CityOfPhiladelphia/mapboard/wiki/Mapboard-Map-Panel)

### BasemapSelectControl

A BasemapToggleControl is a custom widget that can be added to a Leaflet map.

![](https://s3.amazonaws.com/mapboard-images/MapPanel/BasemapSelectControl.JPG)
![](https://s3.amazonaws.com/mapboard-images/MapPanel/BasemapSelectControl_02.JPG)

The props that can be passed to a phila-vue-mapping AddressInput are:
* position

### In a Vue template

In a Vue template, BasemapSelectControl could be included as follows:

    <div v-once>
      <basemap-select-control :position="this.basemapSelectControlPosition" />
    </div>

### In a Mapboard config file

If using Mapboard, the BasemapSelectControl is automatically included on the map if you include any layers of type "imagery".  You can cancel that with the following code in your config:

    imagery: {
      enabled: false
    },

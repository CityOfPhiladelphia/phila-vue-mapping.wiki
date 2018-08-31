### [Back to phila-vue-mapping wiki Home](https://github.com/CityOfPhiladelphia/phila-vue-mapping/wiki)
### [Back to Mapboard Map Panel wiki](https://github.com/CityOfPhiladelphia/mapboard/wiki/Mapboard-Map-Panel)

### OpacitySlider

An opacity slider sets the opacity of a DynamicMapLayer

![](https://s3.amazonaws.com/mapboard-images/MapPanel/MapOpacitySlider.JPG)

### In a Vue template

The phila-vue-mapping component [EsriDynamicMapLayer](https://github.com/CityOfPhiladelphia/phila-vue-mapping/wiki/EsriDynamicMapLayer) contains an `<opacity-slider>` tag within its template:

    <opacity-slider :layer="this.$leafletElement"
                    :position="'topleft'"
                    :initialOpacity="opacity"
    />

### In a Mapboard config file

As of now, if you are using Mapboard to create a site, there is no way to add "OpacitySlider" to the config.  They are entirely included in DynamicMapLayers.

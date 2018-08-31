### [Back to phila-vue-mapping wiki Home](https://github.com/CityOfPhiladelphia/phila-vue-mapping/wiki)
### [Back to Mapboard Map Panel wiki](https://github.com/CityOfPhiladelphia/mapboard/wiki/Mapboard-Map-Panel)

### Leaflet/EsriDynamicMapLayer
![](https://s3.amazonaws.com/mapboard-images/EsriLeaflet/EsriDynamicMapLayer.JPG)

### In a Vue template

    <!-- regmaps -->
    <esri-dynamic-map-layer v-for="(item, key) in this.imageOverlayItems"
                            v-if="shouldShowImageOverlay(item.properties.RECMAP)"
                            :key="key"
                            :url="'//gis.phila.gov/arcgis/rest/services/Atlas/RegMaps/MapServer'"
                            :layers="[0]"
                            :layerDefs="'0:NAME=\'g' + item.properties.RECMAP.toLowerCase() + '.tif\''"
                            :transparent="true"
                            :opacity="0.5"
    />

### In a Mapboard config file

    dynamicMapLayers: {
      stormwater: {
        url: '//gis.phila.gov/arcgis/rest/services/Water/pv_data/MapServer',
        opacity: 1.0
      },
      regmaps: {
        url: '//services.arcgis.com/fLeGjb7u4uXqeF9q/arcgis/rest/services/MASTERMAPINDEX/FeatureServer/',
        opacity: 0.5
      },
    },

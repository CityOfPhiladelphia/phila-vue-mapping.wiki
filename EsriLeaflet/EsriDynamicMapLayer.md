### [Back To Home](https://github.com/CityOfPhiladelphia/phila-vue-mapping/wiki)

### Leaflet/EsriDynamicMapLayer
![](https://s3.amazonaws.com/mapboard-images/EsriLeaflet/EsriDynamicMapLayer.JPG)

Example:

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

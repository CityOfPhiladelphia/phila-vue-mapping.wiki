### [Back To Home](https://github.com/CityOfPhiladelphia/phila-vue-mapping/wiki)

### EsriLeaflet/EsriWebMap
![](https://s3.amazonaws.com/mapboard-images/EsriLeaflet/EsriWebMap.JPG)

Example:

    <!-- webmap -->
    <esri-web-map>
      <esri-web-map-layer v-for="(layer, key) in this.$store.state.map.webMapLayersAndRest"
                          v-if="shouldShowFeatureLayer(layer)"
                          :key="key"
                          :layer="layer.layer"
                          :layerName="layer.title"
                          :layerDefinition="layer.rest.layerDefinition"
                          :opacity="layer.opacity"
                          :type="layer.type2"
      />
    </esri-web-map>

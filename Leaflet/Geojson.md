### [Back to phila-vue-mapping wiki Home](https://github.com/CityOfPhiladelphia/phila-vue-mapping/wiki)
### [Back to Mapboard Map Panel wiki](https://github.com/CityOfPhiladelphia/mapboard/wiki/Mapboard-Map-Panel)

### Leaflet/Geojson

Geojson wraps a [Leaflet GeoJSON](https://leafletjs.com/reference-1.3.4.html#geojson) element in a Vue component.

![](https://s3.amazonaws.com/mapboard-images/Leaflet/Geojson.JPG)

The props that can be passed to a Geojson are:

|prop|description or example|
|---|---|
|geojson||
|fillColor||
|color||
|weight||
|opacity||
|fillOpacity||
|data||

### In a Vue template

The `<geojson>` tag is put inside a `<map_>` tag:

    <map_>
      ...
      <!-- non-reactive geojson features -->
      <geojson v-for="geojsonFeature in geojsonFeatures"
               v-if="shouldShowGeojson(geojsonFeature.key)"
               :geojson="geojsonFeature.geojson"
               :fillColor="geojsonFeature.fillColor"
               :color="geojsonFeature.color"
               :weight="geojsonFeature.weight"
               :opacity="geojsonFeature.opacity"
               :fillOpacity="geojsonFeature.fillOpacity"
               :key="geojsonFeature.key"
               :data="{
                 featureId: geojsonFeature.featureId,
                 tableId: geojsonFeature.tableId
               }"
      />

      <!-- reactive geojson features -->
      <geojson v-for="geojsonFeature in reactiveGeojsonFeatures"
               v-if="shouldShowGeojson(geojsonFeature.key)"
               @l-mouseover="handleMarkerMouseover"
               @l-click="handleMarkerClick"
               @l-mouseout="handleMarkerMouseout"
               :geojson="geojsonFeature.geojson"
               :fillColor="geojsonFeature.fillColor"
               :color="geojsonFeature.color"
               :weight="geojsonFeature.weight"
               :opacity="geojsonFeature.opacity"
               :fillOpacity="geojsonFeature.fillOpacity"
               :key="geojsonFeature.key"
               :data="{
                 featureId: geojsonFeature.featureId,
                 tableId: geojsonFeature.tableId
               }"
      />
      ...
    </map_>

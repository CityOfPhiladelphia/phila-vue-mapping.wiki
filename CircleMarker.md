### [Back to phila-vue-mapping wiki Home](https://github.com/CityOfPhiladelphia/phila-vue-mapping/wiki)
### [Back to Mapboard Map Panel wiki](https://github.com/CityOfPhiladelphia/mapboard/wiki/Mapboard-Map-Panel)

### CircleMarker

The CircleMarker component wraps a [leaflet CircleMarker](https://leafletjs.com/reference-1.3.4.html#circlemarker)
with the Vue framework.

![](https://s3.amazonaws.com/mapboard-images/Leaflet/CircleMarker.JPG)

The props that can be passed to a CircleMarker are:
* latlng
* radius
* fillColor
* color
* weight
* opacity
* fillOpacity
* data
* pane

### In a Vue template

In a Vue T\template, CircleMarker could be included as follows:

    <circle-marker v-for="circleMarker in circleMarkers"
                   @l-mouseover="handleMarkerMouseover"
                   @l-click="handleMarkerClick"
                   @l-mouseout="handleMarkerMouseout"
                   :latlng="circleMarker.latlng"
                   :radius="circleMarker.radius"
                   :fillColor="circleMarker.fillColor"
                   :color="circleMarker.color"
                   :weight="circleMarker.weight"
                   :opacity="circleMarker.opacity"
                   :fillOpacity="circleMarker.fillOpacity"
                   :key="Math.random()"
                   :data="{
                     featureId: circleMarker.featureId,
                     tableId: circleMarker.tableId
                   }"
    />

### In a Mapboard config file

If using Mapboard, calling CircleMarkers as a feature of a Horizontal Table could be done as follows:

    mapOverlay: {
      marker: 'circle',
      style: {
        radius: 6,
        fillColor: '#9400c6',
        color: '#9400c6',
        weight: 1,
        opacity: 1,
        fillOpacity: 1.0
      },
      hoverStyle: {
        radius: 6,
        fillColor: 'yellow',
        color: '#009900',
        weight: 1,
        opacity: 1,
        fillOpacity: 1.0
      }
    },

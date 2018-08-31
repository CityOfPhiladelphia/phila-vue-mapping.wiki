### [Back to phila-vue-mapping wiki Home](https://github.com/CityOfPhiladelphia/phila-vue-mapping/wiki)
### [Back to Mapboard Map Panel wiki](https://github.com/CityOfPhiladelphia/mapboard/wiki/Mapboard-Map-Panel)

### FullScreenMapToggleTab

Used to close the topics temporarily.

![](https://s3.amazonaws.com/mapboard-images/MapPanel/Toggles.JPG)

### In a Vue template

The `<full-screen-map-toggle-tab>` tag is put inside the `<div>` with id 'map-panel-container', but outside the `<map_>` tag:

    <div id="map-panel-container"
         :class="this.mapPanelContainerClass"
    >
      <full-screen-map-toggle-tab v-once />
      <map_>
        ...

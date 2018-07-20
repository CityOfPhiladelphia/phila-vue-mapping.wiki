### [Back To Home](https://github.com/CityOfPhiladelphia/phila-vue-mapping/wiki)

### BasemapToggleControl
![](https://s3.amazonaws.com/mapboard-images/MapPanel/BasemapToggleControl_01.JPG)
![](https://s3.amazonaws.com/mapboard-images/MapPanel/BasemapToggleControl_03.JPG)

Example:

    <div v-once>
      <basemap-toggle-control v-if="shouldShowImageryToggle"
                              v-once
                              :position="'topright'"
      />
    </div>

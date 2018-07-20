### [Back To Home](https://github.com/CityOfPhiladelphia/phila-vue-mapping/wiki)

### LegendControl
![](https://s3.amazonaws.com/mapboard-images/MapPanel/LocationControl.JPG)
![](https://s3.amazonaws.com/mapboard-images/MapPanel/LocationControl_02.JPG)

Example:

    <div v-once>
      <location-control v-once
                        v-if="this.geolocationEnabled"
                        :position="'bottomright'"
      />
    </div>

### [Back To Home](https://github.com/CityOfPhiladelphia/phila-vue-mapping/wiki)

### LegendControl
![](https://s3.amazonaws.com/mapboard-images/MapPanel/LegendControl_01.JPG)
![](https://s3.amazonaws.com/mapboard-images/MapPanel/LegendControl_02.JPG)

Example:

    <div v-once>
      <legend-control v-for="legendControl in Object.keys(legendControls)"
                      :key="legendControl"
                      :position="'bottomleft'"
                      :options="legendControls[legendControl].options"
                      :items="legendControls[legendControl].data"
      />
    </div>

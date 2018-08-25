### [Back To Home](https://github.com/CityOfPhiladelphia/phila-vue-mapping/wiki)

### MeasureControl
![](https://s3.amazonaws.com/mapboard-images/MapPanel/MeasureControl.JPG)

![](https://s3.amazonaws.com/mapboard-images/MapPanel/MeasureControl_02.JPG)

Example:

    <div v-once
         v-if="this.measureControlEnabled"
    >
      <measure-control :position="'bottomleft'" />
    </div>

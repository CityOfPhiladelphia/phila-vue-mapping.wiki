### [Back To Home](https://github.com/CityOfPhiladelphia/phila-vue-mapping/wiki)

### MeasureControl

The MeasureControl is from [this Github project](https://github.com/CityOfPhiladelphia/leaflet-measure).

![](https://s3.amazonaws.com/mapboard-images/MapPanel/MeasureControl.JPG)

![](https://s3.amazonaws.com/mapboard-images/MapPanel/MeasureControl_02.JPG)

### In a Vue template

The `<measure-control>` tag is put inside a `<map_>` tag:

    <map_>
      ...
      <div v-once
           v-if="this.measureControlEnabled"
      >
        <measure-control :position="'bottomleft'" />
      </div>
      ...
    </map_>

### In a Mapboard config file

The measure control is included automatically.

### [Back to phila-vue-mapping wiki Home](https://github.com/CityOfPhiladelphia/phila-vue-mapping/wiki)
### [Back to Mapboard Map Panel wiki](https://github.com/CityOfPhiladelphia/mapboard/wiki/Mapboard-Map-Panel)

### LegendControl

A LegendControl is a custom widget that can be added to a Leaflet map.

![](https://s3.amazonaws.com/mapboard-images/MapPanel/LegendControl_01.JPG)
![](https://s3.amazonaws.com/mapboard-images/MapPanel/LegendControl_02.JPG)

The props that can be passed to a phila-vue-mapping AddressInput are:
* position
* options
* items

### In a Vue template

In a Vue template, LegendControl could be included as follows:

    <div v-once>
      <legend-control v-for="legendControl in Object.keys(legendControls)"
                      :key="legendControl"
                      :position="'bottomleft'"
                      :options="legendControls[legendControl].options"
                      :items="legendControls[legendControl].data"
      />
    </div>

### In a Mapboard config file

If using Mapboard, a "legendControls" object can be added to the config.  It includes objects with options.  One of the options is "topics", which is a list of topics which will show this legend when the topic is activated:

    water: {
      options: {
        topics: ['water'],
        showWithBaseMapOnly: false
      },
      data: {
        'Roof': {
          'background-color': '#FEFF7F',
        },
        'Other Impervious Surface': {
          'background-color': '#F2DCFF',
        }
      }
    },

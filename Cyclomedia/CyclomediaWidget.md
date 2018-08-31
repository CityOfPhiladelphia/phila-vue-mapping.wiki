### [Back to phila-vue-mapping wiki Home](https://github.com/CityOfPhiladelphia/phila-vue-mapping/wiki)
### [Back to Mapboard Map Panel wiki](https://github.com/CityOfPhiladelphia/mapboard/wiki/Mapboard-Map-Panel)

### Cyclomedia/Widget
![](https://s3.amazonaws.com/mapboard-images/Cyclomedia/Widget.JPG)

### In a Vue template

MapPanel.vue:

    <slot class='widget-slot' name="cycloWidget" />

Mapboard.vue:

    <cyclomedia-widget v-if="this.shouldLoadCyclomediaWidget"
                       slot="cycloWidget"
                       v-show="cyclomediaActive"
                       screen-percent="2"
    />

### In a Mapboard config file

    cyclomedia: {
      enabled: true,
      measurementAllowed: false,
      popoutAble: true,
    },

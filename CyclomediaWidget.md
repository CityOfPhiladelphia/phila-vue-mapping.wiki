### [Back To Home](https://github.com/CityOfPhiladelphia/phila-vue-mapping/wiki)

### Cyclomedia/Widget
![](https://s3.amazonaws.com/mapboard-images/Cyclomedia/Widget.JPG)

Example:

MapPanel:

    <slot class='widget-slot' name="cycloWidget" />


MapBoard:

    <cyclomedia-widget v-if="this.shouldLoadCyclomediaWidget"
                       slot="cycloWidget"
                       v-show="cyclomediaActive"
                       screen-percent="2"
    />

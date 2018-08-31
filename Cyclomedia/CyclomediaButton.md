### [Back to phila-vue-mapping wiki Home](https://github.com/CityOfPhiladelphia/phila-vue-mapping/wiki)
### [Back to Mapboard Map Panel wiki](https://github.com/CityOfPhiladelphia/mapboard/wiki/Mapboard-Map-Panel)

### Cyclomedia/Button
![](https://s3.amazonaws.com/mapboard-images/Cyclomedia/Button.JPG)

### In a Vue template

    <div v-once>
      <cyclomedia-button v-if="this.shouldShowCyclomediaButton"
                         v-once
                         :position="'topright'"
                         :link="'cyclomedia'"
                         :imgSrc="'../../src/assets/cyclomedia.png'"
                         @click="handleCyclomediaButtonClick"
      />
    </div>

### In a Mapboard config file

    cyclomedia: {
      enabled: true,
      measurementAllowed: false,
      popoutAble: true,
    },

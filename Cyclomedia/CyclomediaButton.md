### [Back To Home](https://github.com/CityOfPhiladelphia/phila-vue-mapping/wiki)

### Cyclomedia/Button
![](https://s3.amazonaws.com/mapboard-images/Cyclomedia/Button.JPG)

Example:

    <div v-once>
      <cyclomedia-button v-if="this.shouldShowCyclomediaButton"
                         v-once
                         :position="'topright'"
                         :link="'cyclomedia'"
                         :imgSrc="'../../src/assets/cyclomedia.png'"
                         @click="handleCyclomediaButtonClick"
      />
    </div>

### [Back To Home](https://github.com/CityOfPhiladelphia/phila-vue-mapping/wiki)

### Pictometry/Button
![](https://s3.amazonaws.com/mapboard-images/Pictometry/Button.JPG)

Example:

    <div v-once>
      <pictometry-button v-if="this.shouldShowPictometryButton"
                         v-once
                         :position="'topright'"
                         :link="'pictometry'"
                         :imgSrc="'../../src/assets/pictometry.png'"
      />
    </div>

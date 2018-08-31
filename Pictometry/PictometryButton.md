### [Back to phila-vue-mapping wiki Home](https://github.com/CityOfPhiladelphia/phila-vue-mapping/wiki)
### [Back to Mapboard Map Panel wiki](https://github.com/CityOfPhiladelphia/mapboard/wiki/Mapboard-Map-Panel)

### Pictometry/Button
![](https://s3.amazonaws.com/mapboard-images/Pictometry/Button.JPG)

### In a Vue template

    <div v-once>
      <pictometry-button v-if="this.shouldShowPictometryButton"
                         v-once
                         :position="'topright'"
                         :link="'pictometry'"
                         :imgSrc="'../../src/assets/pictometry.png'"
      />
    </div>

### In a Mapboard config file

    pictometry: {
      enabled: true,
    },

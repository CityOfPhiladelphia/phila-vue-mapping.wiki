### [Back to phila-vue-mapping wiki Home](https://github.com/CityOfPhiladelphia/phila-vue-mapping/wiki)
### [Back to Mapboard Map Panel wiki](https://github.com/CityOfPhiladelphia/mapboard/wiki/Mapboard-Map-Panel)

### Pictometry/Layer
![](https://s3.amazonaws.com/mapboard-images/Pictometry/Layer.JPG)

### In a Vue template

    <pictometry-widget v-if="this.shouldLoadPictometryWidget"
                       slot="pictWidget"
                       v-show="pictometryActive"
                       :apiKey="this.ak"
                       :secretKey="this.sk"
    >
      <layer v-if="this.pictometryActive" />
    </pictometry-widget>

### In a Mapboard config file

    pictometry: {
      enabled: true,
    },

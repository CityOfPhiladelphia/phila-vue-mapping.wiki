### [Back to phila-vue-mapping wiki Home](https://github.com/CityOfPhiladelphia/phila-vue-mapping/wiki)
### [Back to Mapboard Map Panel wiki](https://github.com/CityOfPhiladelphia/mapboard/wiki/Mapboard-Map-Panel)

### Pictometry/Layer
![](https://s3.amazonaws.com/mapboard-images/Pictometry/Layer.JPG)

### In a Vue template

    <layer v-if="this.pictometryActive" />

### In a Mapboard config file

    pictometry: {
      enabled: true,
    },

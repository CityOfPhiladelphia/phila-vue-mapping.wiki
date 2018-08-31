### [Back to phila-vue-mapping wiki Home](https://github.com/CityOfPhiladelphia/phila-vue-mapping/wiki)
### [Back to Mapboard Map Panel wiki](https://github.com/CityOfPhiladelphia/mapboard/wiki/Mapboard-Map-Panel)

### Cyclomedia/RecordingCircle
![](https://s3.amazonaws.com/mapboard-images/Cyclomedia/RecordingCircle.JPG)

### In a Vue template

    <cyclomedia-recording-circle v-for="recording in cyclomediaRecordings"
                                 v-if="cyclomediaActive"
                                 :key="recording.imageId"
                                 :imageId="recording.imageId"
                                 :latlng="[recording.lat, recording.lng]"
                                 :size="1.2"
                                 :color="'#3388ff'"
                                 :weight="1"
                                 @l-click="handleCyclomediaRecordingClick"
    />

### In a Mapboard config file

    cyclomedia: {
      enabled: true,
      measurementAllowed: false,
      popoutAble: true,
    },

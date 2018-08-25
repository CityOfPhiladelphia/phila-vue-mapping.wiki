### [Back To Home](https://github.com/CityOfPhiladelphia/phila-vue-mapping/wiki)

### Cyclomedia/RecordingCircle
![](https://s3.amazonaws.com/mapboard-images/Cyclomedia/RecordingCircle.JPG)

Example:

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

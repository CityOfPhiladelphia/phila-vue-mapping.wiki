### [Back to phila-vue-mapping wiki Home](https://github.com/CityOfPhiladelphia/phila-vue-mapping/wiki)
### [Back to Mapboard Map Panel wiki](https://github.com/CityOfPhiladelphia/mapboard/wiki/Mapboard-Map-Panel)

### AddressCandidateList

A phila-vue-mapping AddressInput is a custom widget that can be added to a Leaflet map.

![](https://s3.amazonaws.com/mapboard-images/MapPanel/MapAddressCandidateList.JPG)

The props that can be passed to a phila-vue-mapping AddressInput are:
* position

In a Vue Template, AddressInput could be included as follows:

    <div v-once>
      <AddressInput :position="this.addressInputPosition"
                    :placeholder="this.addressInputPlaceholder"
      />
    </div>
    <AddressCandidateList v-if="this.addressAutocompleteEnabled"
                          :position="this.addressInputPosition"
    />

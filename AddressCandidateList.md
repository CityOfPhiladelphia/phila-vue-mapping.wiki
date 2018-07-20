### [Back To Home](https://github.com/CityOfPhiladelphia/phila-vue-mapping/wiki)

### AddressCandidateList
![](https://s3.amazonaws.com/mapboard-images/MapPanel/MapAddressCandidateList.JPG)

Example:

    <div v-once>
      <AddressInput v-if="this.shouldShowAddressInput"
                    :position="this.addressInputPosition" />
    </div>
    <AddressCandidateList v-if="this.addressAutocompleteEnabled && this.shouldShowAddressInput"
                          :position="this.addressInputPosition"
    />

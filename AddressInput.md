### [Back To Home](https://github.com/CityOfPhiladelphia/phila-vue-mapping/wiki)

### AddressInput
![](https://s3.amazonaws.com/mapboard-images/MapPanel/MapAddressInput.JPG)

Example:

    <div v-once>
      <AddressInput v-if="this.shouldShowAddressInput"
                    :position="this.addressInputPosition" />
    </div>

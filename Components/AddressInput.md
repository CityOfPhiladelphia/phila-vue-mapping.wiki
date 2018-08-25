### [Back to phila-vue-mapping wiki Home](https://github.com/CityOfPhiladelphia/phila-vue-mapping/wiki)
### [Back to Mapboard Map Panel wiki](https://github.com/CityOfPhiladelphia/mapboard/wiki/Mapboard-Map-Panel)

### AddressInput

A phila-vue-mapping AddressInput is a custom widget that can be added to a Leaflet map.

![](https://s3.amazonaws.com/mapboard-images/MapPanel/MapAddressInput.JPG)

The props that can be passed to a phila-vue-mapping AddressInput are:
* position
* placeholder

### In a Vue template

In a Vue template, AddressInput could be included as follows:

    <div v-once>
      <AddressInput :position="this.addressInputPosition"
                    :placeholder="this.addressInputPlaceholder"
      />
    </div>

### In a Mapboard config file

If using Mapboard, the phila-vue-mapping AddressInput is automatically included on the map.  The default placeholder is "Search the map".  If you want to change that, you can include the following object in your config:

    addressInput: {
      width: 415,
      position: 'right',
      autocompleteEnabled: true,
      autocompleteMax: 15,
      placeholder: 'Search for an address',
    },

Note - width and position actually do not affect the phila-vue-mapping addressInput, as the only position where the input works is the topleft, and the input should not be made too wide.  Those options are for the phila-vue-comps AddressInput which is controlled by the same object of the config.

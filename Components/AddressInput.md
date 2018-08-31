### [Back to phila-vue-mapping wiki Home](https://github.com/CityOfPhiladelphia/phila-vue-mapping/wiki)
### [Back to Mapboard Map Panel wiki](https://github.com/CityOfPhiladelphia/mapboard/wiki/Mapboard-Map-Panel)

### AddressInput

A phila-vue-mapping AddressInput is a custom widget that can be added to a Leaflet map.

![](https://s3.amazonaws.com/mapboard-images/MapPanel/MapAddressInput.JPG)

The props that can be passed to a phila-vue-mapping AddressInput are:
* position
* placeholder

### In a Vue template

In a Vue template, the `<AddressInput>` tag is put inside a `<map_>` tag::

    <map_>
      ...
      <div v-once>
        <address-input :position="this.addressInputPosition"
                       :placeholder="this.addressInputPlaceholder"
        />
      </div>
      ...
    </map_>

### In a Mapboard config file

If using Mapboard, the phila-vue-mapping AddressInput is automatically included on the map.

You can still include it in main.js, in order to override defaults.

Note that some of the options you can use are only used by the corresponding AddressInput.vue component of the library [phila-vue-comps](https://github.com/CityOfPhiladelphia/phila-vue-comps/wiki/AddressInput).  They do not affect the addressInput on the map, but only the other one that appears in the topics panel if the map is not included or hidden:

|option|definition|only for topic panel?|required?|
|---|---|---|---|
|width|sets the width|true|no, default is 350px|
|position|sets the position, options are left, right, center|true|no, default is right|
|autocompleteEnabled|turns on autocomplete|false|no, default is false|
|autocompleteMax|if autocomplete is turned on, sets max number of suggestions|false|no|
|placeholder|sets the placeholder text|false|no, default is "Search the map"|

Example:

    addressInput: {
      width: 415,
      position: 'right',
      autocompleteEnabled: false,
      autocompleteMax: 15,
      placeholder: 'Search the map',
    },

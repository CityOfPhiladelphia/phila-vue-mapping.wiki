# Welcome to the phila-vue-mapping (pvm) wiki!

## What is phila-vue-mapping ([@phila/vue-mapping](https://www.npmjs.com/package/@phila/vue-mapping) in [npmjs.com](https://npmjs.com))?

phila-vue-mapping (pvm) is a library of vue components which can be used in any vue project.  Many of these components wrap specific objects from Leaflet and Esri-Leaflet so that they can be used with vue.

pvm does not run code to initiate a Vue instance or Vuex store.  It is basically just a bunch of unrelated .vue files. It also includes:

* main.js – imports and exports all of the .vue files
* store.js – creates and exports an object called ‘store’ which has some functions for using and storing data for the components
* A util folder with 2 files specific to tasks:
  * svg-icon.js
  * triangle-icon.js
  * unique-id.js

In a project that USES pvm, you would:

* In package.json add the dependency "@phila/vue-mapping": "2.0.5", or in index.html add:

        <script src=“//unpkg.com/@phila/vue-mapping@2.0.5/dist/phila-vue-mapping.js></script>

* Initiate the Vue instance and Vuex store, import the @phila/vue-mapping package, and use individual .vue components from it

## Components

Mapbox:

* [GlMap](https://github.com/CityOfPhiladelphia/phila-vue-mapping/wiki/GlMap)
* [CanvasLayer](https://github.com/CityOfPhiladelphia/phila-vue-mapping/wiki/CanvasLayer)
* [GeojsonLayer](https://github.com/CityOfPhiladelphia/phila-vue-mapping/wiki/GeojsonLayer)
* [ImageLayer](https://github.com/CityOfPhiladelphia/phila-vue-mapping/wiki/ImageLayer)
* [RasterLayer](https://github.com/CityOfPhiladelphia/phila-vue-mapping/wiki/RasterLayer)
* [VectorLayer](https://github.com/CityOfPhiladelphia/phila-vue-mapping/wiki/VectorLayer)
* [VideoLayer](https://github.com/CityOfPhiladelphia/phila-vue-mapping/wiki/VideoLayer)
* [CircleMarker](https://github.com/CityOfPhiladelphia/phila-vue-mapping/wiki/MglCircleMarker)
* [Marker](https://github.com/CityOfPhiladelphia/phila-vue-mapping/wiki/MglMarker)
* [Popup](https://github.com/CityOfPhiladelphia/phila-vue-mapping/wiki/MglPopup)

Leaflet:

* [Map_](https://github.com/CityOfPhiladelphia/phila-vue-mapping/wiki/Map_)
* [CircleMarker](https://github.com/CityOfPhiladelphia/phila-vue-mapping/wiki/CircleMarker)
* [ControlCorner](https://github.com/CityOfPhiladelphia/phila-vue-mapping/wiki/ControlCorner)
* [Geojson](https://github.com/CityOfPhiladelphia/phila-vue-mapping/wiki/Geojson)
* [PopUp](https://github.com/CityOfPhiladelphia/phila-vue-mapping/wiki/PopUp)


Esri-Leaflet:

* [EsriDynamicMapLayer](https://github.com/CityOfPhiladelphia/phila-vue-mapping/wiki/EsriDynamicMapLayer)
* [EsriTiledMapLayer](https://github.com/CityOfPhiladelphia/phila-vue-mapping/wiki/EsriTiledMapLayer)
* [EsriWebMap](https://github.com/CityOfPhiladelphia/phila-vue-mapping/wiki/EsriWebMap)


Components:

* [MapAddressInput](https://github.com/CityOfPhiladelphia/phila-vue-mapping/wiki/MapAddressInput)
* [MapAddressCandidateList](https://github.com/CityOfPhiladelphia/phila-vue-mapping/wiki/MapAddressCandidateList)
* [OpacitySlider](https://github.com/CityOfPhiladelphia/phila-vue-mapping/wiki/OpacitySlider)
* [BasemapToggleControl](https://github.com/CityOfPhiladelphia/phila-vue-mapping/wiki/BasemapToggleControl)
* [BasemapSelectControl](https://github.com/CityOfPhiladelphia/phila-vue-mapping/wiki/BasemapSelectControl)
* [LegendControl](https://github.com/CityOfPhiladelphia/phila-vue-mapping/wiki/LegendControl)
* [LocationControl](https://github.com/CityOfPhiladelphia/phila-vue-mapping/wiki/LocationControl)
* [MeasureControl](https://github.com/CityOfPhiladelphia/phila-vue-mapping/wiki/MeasureControl)
* [FullScreenMapToggleTab](https://github.com/CityOfPhiladelphia/phila-vue-mapping/wiki/FullScreenMapToggleTab)
* [PngMarker](https://github.com/CityOfPhiladelphia/phila-vue-mapping/wiki/PngMarker)
* [VectorMarker](https://github.com/CityOfPhiladelphia/phila-vue-mapping/wiki/VectorMarker)


Cyclomedia:

* [Button](https://github.com/CityOfPhiladelphia/phila-vue-mapping/wiki/CyclomediaButton)
* [Widget](https://github.com/CityOfPhiladelphia/phila-vue-mapping/wiki/CyclomediaWidget)
* [RecordingCircle](https://github.com/CityOfPhiladelphia/phila-vue-mapping/wiki/CyclomediaRecordingCircle)
* [SvgViewConeMarker](https://github.com/CityOfPhiladelphia/phila-vue-mapping/wiki/SvgViewConeMarker)


Pictometry:

* [Button](https://github.com/CityOfPhiladelphia/phila-vue-mapping/wiki/PictometryButton)
* [Widget](https://github.com/CityOfPhiladelphia/phila-vue-mapping/wiki/PictometryWidget)
* [Layer](https://github.com/CityOfPhiladelphia/phila-vue-mapping/wiki/PictometryLayer)
* [PngMarker](https://github.com/CityOfPhiladelphia/phila-vue-mapping/wiki/PictometryPngMarker)
* [ViewCone](https://github.com/CityOfPhiladelphia/phila-vue-mapping/wiki/PictometryViewCone)

## The Store

Instructions for using the pvm Store are [here](https://github.com/CityOfPhiladelphia/phila-vue-mapping/wiki/Store)

## Future Work

### Replacing Forked Dependencies

Check out more info about forked dependencies [here](https://github.com/CityOfPhiladelphia/phila-vue-mapping/wiki/ForkedDependencies)

### Handling Vector Tiles

Check out more info about vector tiles [here](https://github.com/CityOfPhiladelphia/phila-vue-mapping/wiki/VectorTiles)

### Adding Mapbox GL components

We are compiling information [here](https://github.com/CityOfPhiladelphia/phila-vue-mapping/wiki/Mapbox-GL-JS) about adding [Mapbox GL JS](https://docs.mapbox.com/mapbox-gl-js/api/) components to phila-vue-mapping

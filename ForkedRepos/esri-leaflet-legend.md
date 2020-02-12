### [Back to phila-vue-mapping wiki Home](https://github.com/CityOfPhiladelphia/phila-vue-mapping/wiki)
### [Back to Forked Dependencies](https://github.com/CityOfPhiladelphia/phila-vue-mapping/wiki/ForkedDependencies)

## esri-leaflet-legend

Our fork is [here](https://github.com/CityOfPhiladelphia/esri-leaflet-legend).

This dependency is used by [Layerboard](https://github.com/CityOfPhiladelphia/layerboard), for creating legends for any layer in an app like [Openmaps](https://openmaps.phila.gov/).

![](https://mapboard-images.s3.amazonaws.com/phila-vue-mapping/ForkedDependencies/EsriLeafletLegend_02.JPG)
![](https://mapboard-images.s3.amazonaws.com/phila-vue-mapping/ForkedDependencies/EsriLeafletLegend_01.JPG)

This fork houses the file "esri-leaflet-legend-compat-src-edit.js".

This file was edited directly, rather than having edited the source files and re-compiling them.

It is a dependency of phila-vue-mapping, used by "src/esri-leaflet/LegendBox.vue"

The LegendBox.vue is used by layerboard to draw legends in the topic panel.

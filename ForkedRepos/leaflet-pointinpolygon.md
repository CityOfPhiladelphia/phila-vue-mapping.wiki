### [Back to phila-vue-mapping wiki Home](https://github.com/CityOfPhiladelphia/phila-vue-mapping/wiki)
### [Back to Forked Dependencies](https://github.com/CityOfPhiladelphia/phila-vue-mapping/wiki/ForkedDependencies)

## Leaflet.PointInPolygon

Our fork is [here](https://github.com/CityOfPhiladelphia/Leaflet.PointInPolygon).

This dependency is used by [Layerboard](https://github.com/CityOfPhiladelphia/layerboard).

In main.js, there is the line:

    import 'Leaflet-PointInPolygon/wise-leaflet-pip.js';

We had to have our own fork, so that we could add a dummy package.json file. It does not actually make this a package, but it makes node npm install the repo correctly.

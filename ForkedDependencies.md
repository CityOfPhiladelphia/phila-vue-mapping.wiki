### [Back To Home](https://github.com/CityOfPhiladelphia/phila-vue-mapping/wiki)

## Forked Dependencies

There are many packages we use to make phila-vue-mapping work, but for one of a number of reasons,
there is no released version of the package that works any more.

The reasons this might have happened include:

* We needed to make a tiny adjustment to make the package work with phila-vue-mapping
* We needed much more functionality than the package provided
* The package was not updated, and it or its dependencies became problems

Because we forked the repos, we could not do our own npm release (it does not allow releases of forks).

We therefore put the latest commits we make directly into package.json files so that we can incorporate our changes.

These packages include:

|package|our last update|last updated previous to our fork|
|---|---|---|
|[esri-leaflet-legend](https://github.com/CityOfPhiladelphia/esri-leaflet-legend)|May 5, 2019|July 4, 2017|
|[leaflet-measure](https://github.com/CityOfPhiladelphia/leaflet-measure)|March 20, 2019|April 8, 2018|
|[leaflet-vector-icon](https://github.com/CityOfPhiladelphia/leaflet-vector-icon)|March 20, 2019|Oct 20, 2016|
|[L.esri.WebMap](https://github.com/CityOfPhiladelphia/L.esri.WebMap)|Oct 22, 2019|May 11, 2018 but mostly idle since 2016|
|[Leaflet.PointInPolygon](https://github.com/CityOfPhiladelphia/Leaflet.PointInPolygon)|||
|[SDLeafletDraw](https://github.com/CityOfPhiladelphia/SDLeafletDraw)|||

The next ones are dependencies of [L.esri.WebMap](https://github.com/CityOfPhiladelphia/L.esri.WebMap):

|package|our last update|last updated previous to our fork|
|---|---|---|
|[esri-leaflet-vector](https://github.com/CityOfPhiladelphia/esri-leaflet-vector)|||
|[leaflet-omnivore](https://github.com/CityOfPhiladelphia/leaflet-omnivore)|||

This is not an official fork, but we took the minimized cyclomedia code and put it in github and aws.  We had to do this
because we found that the leaflet map would not be pannable on an iphone or ipad unless we did.

* [cyclomedia-mapboard](https://github.com/CityOfPhiladelphia/cyclomedia-mapboard)

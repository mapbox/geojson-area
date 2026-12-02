# geojson-area

Calculate the area inside of any [GeoJSON](http://geojson.org/) geometry.

## usage

    npm install @mapbox/geojson-area

## example

Each position is a longitude and latitude in degrees. A Polygon contains
an array of rings, and each ring repeats its first position at the end.

```js
var geojsonArea = require('@mapbox/geojson-area');

var square = {
    type: 'Polygon',
    coordinates: [
        [[0, 0], [2, 0], [2, 2], [0, 2], [0, 0]]
    ]
};
var area = geojsonArea.geometry(square); // square meters
```

### Area shared by two polygons

First find their intersection, then pass its geometry to `geometry()`.
This example uses the square above and Turf's `@turf/intersect` and
`@turf/helpers` packages.

```js
var intersect = require('@turf/intersect').intersect;
var helpers = require('@turf/helpers');

var other = helpers.polygon([[[1, 0], [3, 0], [3, 1], [1, 1], [1, 0]]]);
var polygons = helpers.featureCollection([helpers.feature(square), other]);
var overlap = intersect(polygons);
var overlapArea = overlap ? geojsonArea.geometry(overlap.geometry) : 0;
```

The shared region in this example covers about 12,391,399,902 square meters.
Disjoint polygons give an area of zero.

## api

### `geojsonArea.geometry(obj)`

Given a Geometry object, return contained
area as square meters. Invalid input will return `null`.

Adapted from [OpenLayers](http://openlayers.org/)

## publishing

Pull Requests to `main` automatically publish a new version based on the PR's title prefix (`major:`, `minor:` or `patch:`) to the npmjs registry.

The published version in the registry is the source of truth for the package version, but you can manually increment the `package.json`'s `version`.

### pre-release versions on other branches

For testing in downstream projects, you can manually trigger the "NPM release" workflow on a branch to publish a pre-release tagged with the short commit sha (e.g. `0.2.2-aa79c6a`) under the npm `prerelease` dist-tag, without affecting `latest`. Check the workflow results for the published version.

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

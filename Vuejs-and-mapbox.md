# Your tasks
## Integrate Mapbox into your Vue.js project
* Install [mapbox-gl](https://docs.mapbox.com/mapbox-gl-js/api/) using the module bundler option.
* Create a view in your project.
* Import mapbox-gl in your view.
* Create a [lifecycle hook](https://vuejs.org/v2/guide/instance.html#Instance-Lifecycle-Hooks) for `mounted` and intialize a map.
* Create an [access token](https://blog.mapbox.com/url-restrictions-for-access-tokens-5f7f7eb90092) for your your Netlify url and for localhost.
* Load a new stylesheet into your project.

## Add a gpx-track to your map using Contentful
* Convert your track to GeoJson. You can use a tool like [To GeoJson](https://mapbox.github.io/togeojson/)
* Add JSON field to your content type.
* Copy the GeoJson into to the JSON field.
* Access the contentful data in your Vue.js app and [display the GeoJson line](https://docs.mapbox.com/mapbox-gl-js/example/geojson-line/).
Template values are looked up by calling functions from `urlSegments` in the adapter. ember-data-url-templates provides a number of default `urlSegments`.

## Default `urlSegments`

`host`, `namespace`, and `pathForType` are delegated from the adapter.

`id`, and `query` are retrieved from `buildURL` parameters.

All other values come from `query` or `snapshot`, trying `query` first.

## Custom `urlSegments`

TODO: Document how to configure urlSegments, what arguments they receive, and getting the id from snapshots.
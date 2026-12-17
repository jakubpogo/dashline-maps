# Dashline speed limits

Speed limits of roads in the United Kingdom, as small JSON files for Dashline, a driving display for
smart glasses. Made from OpenStreetMap data of 2026-12-16T21:21:18Z, extracted by
[Geofabrik](https://download.geofabrik.de/).

© [OpenStreetMap contributors](https://www.openstreetmap.org/copyright). This database is made
available under the [Open Database License 1.0](https://opendatacommons.org/licenses/odbl/1-0/).

The data may be wrong or out of date. Always follow the signs on the road.

## Format

`uk/<lat>/<lon>.json` covers 0.05° by 0.05°, where `<lat>` is `floor(latitude * 20)` and `<lon>` is
`floor(longitude * 20)`. `date` is the date of the data. Each entry in `ways` is `[OSM way id, forward limit, backward limit, points]`.
A limit is empty when unknown, or when it isn't a real UK limit (5 to 70 mph in steps of 5), and `null` when that direction can't be driven. `points` holds latitude
and longitude, then the difference to each next point, in units of 0.00001°.

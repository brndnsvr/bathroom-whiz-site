Merged restroom location list (ODbL). Written by the import tool.

- `restrooms.geojson.gz`: gzipped GeoJSON, one Point feature per restroom. Properties match the app's
  Restroom record (`access`, `accessible`, `changingTable`, `genderNeutral`,
  `needsCode`, `openingHours`, `source`, `sourceID`, `mergedSourceIDs`). A yes/no
  field that is missing means unknown.
- Coverage: United States (OpenStreetMap plus NYC Open Data).
- License: [ODbL 1.0](https://opendatacommons.org/licenses/odbl/). © OpenStreetMap contributors.

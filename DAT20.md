# Export Mycore geo data to geoJSON

## Description
Georeferenced data might be contributed to Pleiades and thus become usable in the Pelagios Commons for related resources. A json schema is being elaborated [here](https://github.com/isawnyu/pleiades.comprehensive)

## Notes
Some initial work has been done to convert MyCore XML to something similar to the geoJSON in the example
Currently the schema does not take altitude, which is recorded in the mycore data

## Implementation
The transoform is operated by a [simple XSLT](https://github.com/SChAth/ScAthiop/blob/master/places/mycore2geojson.xsl). All data in MyCore needs to be downloaded and converted. 
a [sample map](https://github.com/SChAth/ScAthiop/blob/master/places/map.html) layer visualized with leaflet has also been prepared for testing

Some more churches/institutions with coordinates can be found in [this file](https://docs.google.com/spreadsheets/d/1cX2hfO_TkybB47L-ZwtRIWcS4n7mT8IGN4UbrW-yz9Q/edit#gid=615569177)
these are the same which are in Institutions in mycore, but mycore should be preferred over these records.

[Another gazeetter, with coordinates but with simplified toponyms](https://docs.google.com/spreadsheets/d/16sJ2PT79jtVWLQwe87JYSOQYYqlJWyqdrHCOp-4gX-s/edit#gid=435629827).
 
## Prerequisites
Data needs to have coordinates.


[back to list](spec)
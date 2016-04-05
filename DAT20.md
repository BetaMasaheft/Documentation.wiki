# Export Mycore geo data to geoJSON

## Description
Georeferenced data might be contributed to Pleiades and thus become usable in the Pelagios Commons for related resources. A json schema is being elaborated [here](https://github.com/isawnyu/pleiades.comprehensive)

## Notes
Some initial work has been done to convert MyCore XML to something similar to the geoJSON in the example
Currently the schema does not take altitude, which is recorded in the mycore data

## Implementation
The transoform is operated by a [simple XSLT](https://github.com/SChAth/ScAthiop/blob/master/places/mycore2geojson.xsl). All data in MyCore needs to be downloaded and converted. 
a [sample map](https://github.com/SChAth/ScAthiop/blob/master/places/map.html) layer visualized with leaflet has also been prepared for testing

Some more churches/institutions with coordinates can be found in [this file](https://drive.google.com/drive/blank?action=locate&id=0B7NdrqhsfCU-bXNIV0lYcFVVY19Pa0FmR2Z4bkx0Q2F2d3RB)
## Prerequisites
Data needs to have coordinates.


[back to list](spec)
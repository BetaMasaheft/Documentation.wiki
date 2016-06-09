# Authority lists in TEI

## Description
Authority lists in a google spreadsheet need to be converted to XML file for omogeneous usage in the project framework

## Notes
Editing of this data will continue in the framework and will include entity specification

## Implementation
Data has been downloaded to an XML format, then converted with a una tantum [XSLT transformation](https://github.com/SChAth/ScAthiop/blob/master/auth/google2TEIauthority.xsl) the file reflects the last transformation only, it has been modified while working.

## Prerequisites

## Progress
All data in [google spreadsheet](https://docs.google.com/spreadsheets/d/1a0LtliOVuXoRcDhgj3p5V1Z2i-M5k5_MkT6YgPgh04s/edit#gid=991147945) has been transformed to TEI valid (TEI-all schema) XML files.
For [titles, offices](https://github.com/SChAth/ScAthiop/blob/master/auth/lists/TitlesOffices.xml) and [ethic/language](https://github.com/SChAth/ScAthiop/blob/master/auth/lists/EthnicLangUnit.xml) there is a taxonomy file, for
[places](https://github.com/SChAth/ScAthiop/tree/master/auth/Places), [texts](https://github.com/SChAth/ScAthiop/tree/master/auth/Texts) and [persons](https://github.com/SChAth/ScAthiop/tree/master/auth/People) a list or canon pointing to each file and one
file for each instance named after the given id.

As of 6 June, see: https://github.com/SChAth/ScAthiop/wiki/taxonomies
There is now a record for each entry, which can host a definition etc. taxonomy.xml carries instead the hierarchy information only, so that this can be expressed but doe not limit usage of categories for definitions and relations. 
[back to list](spec)
# Export Mycore data to TEI

## Description
Catalogue records from Ethio-Sphere project like http://mycms-vs03.rrz.uni-hamburg.de/domlib/receive/domlib_document_00000015 can be transformed in TEI records to constitute the basic needs for a catalogue records encoding. 

## Notes
10 of these records have been initially used for a conversion. It would be useful to get a data dump or access to the all collection. [I13](https://github.com/SChAth/ScAthiop/issues/13)

## Implementation
una tantum XSLT transformation. The XSLT can not only map but in many cases also split and structure information in the coherently entered data.

Needs to add publicationStmt date taking it from the myCore original last modified date (not creation date?) 

Institutions should be exported to a separate institution file, containing place references.
Coordinates in MyCore refer to the institution and not to the settlement. 

Extract separately from the myCore data a table with the bibliographies.
title of the work | manuscript ref-id | literature | editions

## Prerequisites
homogeneous data in mycore text fields

## Progress
* an [XSLT](https://github.com/SChAth/ScAthiop/blob/master/catalogue/mycore2TEI.xsl) has been prepared to take myCore and transform it in valid TEI-all XML catalogue records. this requires two steps because of html/richtext escaped in the XML view of the mycore data. The second step simply cleans from spurious [elements](https://github.com/SChAth/ScAthiop/blob/master/catalogue/removeSpan.xsl) the [result documents](https://github.com/SChAth/ScAthiop/tree/master/catalogue/valid).

[back to list](spec)
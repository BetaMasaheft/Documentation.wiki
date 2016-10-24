# Postprocessing of Entered Data

## Description

This is now implemented. 
A call to bm/tei/ID.xml returns a TEI file with the data described below.
A call to bm/ID.xml returns the source TEI from REST.

Data is entered witha a template or a form in a simplified form to speed up the process and transformed before going to production with several standard information.

## Notes

* `publicationStmt/date` is added and contains date and time of upload. will constitute the first online publication date and be comparable to the last update stored in the `change` section
* lists and drivers as canon, gazeteer, etc. should be updated starting from existing files
* bibliography should be pulled from Zotero in TEI BEFORE indexing, so the API call needs to happen between data entry and indexing in Exist. insert the TEI full record and then reapply style.
* all uris to be expanded
* all references to be exapnded
* all names in meaningful items to be expanded
* relations need to have uris in a ref rather than @name
* ref/@ref with url temporary base url https://www.betamasaheft.uni-hamburg.de/ POSTPROCESS
* no intext biblStruct (from Zotero) only plain bibl POSTPROCESS
* <material>parchment</material> not @key also in element binding POSTPROCESS
* <condition key="good"/> —> <condition>good</condition> POSTPROCESS
* no objectType but  @form="codex" in objectDesc. takes also scroll, leaf or other POSTPROCESS + BM-SCHEMA-DELTA for list of values
* custEvent in element, not in type POSTPROCESS
* element keyword require @scheme POSTPROCESS
* no corresp in langUsage POSTPROCESS
* bibl from Zotero
* expand titles, placeNames, persNames and refs and locus where they don’t have text in input
 

## Implementation

1. update files as from [changes to align with syriaca.org](https://github.com/SChAth/ScAthiop/issues/86) as much as possible
1. update editing schema to validate such files
1. update guidelines and templates accordingly
1. update preview accordingly
1. finalize postprocessing stylesheet
1. edit publication schema and validate postprocessed files to it

result files should validate to the enrich-betamesaheft.rng schema 
https://github.com/SChAth/ScAthiop/wiki/ARC6

## Prerequisites


[back to list](spec)
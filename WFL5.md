# Postprocessing of Entered Data

## Description

Data is entered witha a template or a form in a simplified form to speed up the process and transformed before going to production with several standard information.

## Notes

* `publicationStmt/date` is added and contains date and time of upload. will constitute the first online publication date and be comparable to the last update stored in the `change` section
* lists and drivers as canon, gazeteer, etc. should be updated starting from existing files
* bibliography should be pulled from Zotero in TEI BEFORE indexing, so the API call needs to happen between data entry and indexing in Exist. insert the TEI full record and then reapply style.
* all uris to be expanded
* all references to be exapnded
* all names in meaningful items to be expanded
* relations need to have uris in a ref rather than @name

## Implementation

## Prerequisites


[back to list](spec)
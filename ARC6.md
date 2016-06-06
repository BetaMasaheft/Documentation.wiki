# TEI schema for validation of expanded files

## Description

TEI data entered with editing schema needs to be transformed in proper TEI and validate to a schema

## Notes
see for changes to schema https://github.com/SChAth/ScAthiop/issues/86
See for post process items https://github.com/SChAth/ScAthiop/wiki/WFL5

BM-SCHEMA Differences from syriaca.org schema for mss

* no @type in TEI
* in title type= Complete not accepted. Uniform or Supplied. check values.
* @evidence not supported in title 
* extent dimensions without type 
* measure with @unit into height, width, depth
* unit allowed NOT mm but CM
* no @type="blank" 
* leaves into a measure @type=‘composition’. ONLY 1 
* no support for measure unit quire. 
* no support for measure/ dim in items of collation. collation is given as a string in a paragraph 
* script Ethiopic not allowed, and use of language abbreviation in script. 
* instead of type in desc, syriaca uses a project specifica attribute syriaca-tag in item, not in desc. BM-SCHEMA-DELTA
* particDesc not used by syriaca 
* decoNote not supported into binding, material can be expressed in binding/condition BM-SCHEMA-DELTA


## Implementation

the files should then validate also to Syriaca and e-codices schema for manuscript andgazeteers
 
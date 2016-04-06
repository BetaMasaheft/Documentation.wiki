# TEI schema

## Description
a schema should be produced and maintained with ROMA for id values, autority lists and restricted values for types e.g.

## Notes


* some info will only use manuscripts ids and produce separate files
* some info will be with the TEXT, not with the manuscript
* for people and places and index, update files to use full value. normalization should be performed first on the abbreviations (get distinct values out of it and compare to list in EAE see [DAT22](DAT22) and [DAT23](DAT23)
* a date is always needed
* binding/@contemporary needs an extra value=partly
* add fol in values for citedRange/@unit
* `xml:id` compulsory in items in `collation` (q\d+), handNote (h\d+), msPart (p\d+), msItem(i\d+), msDesc (always=ms), binding (always=binding), colophon (always=colophon), decoNote (d\d+), items in additions (a\d+) o (e\d+), items in ab[@subtype=dividers] (div\d+)
* require `@corresp` for `placeName`, `persName`, `title`, `repository`
 


## Implementation

## Prerequisites


[back to list](spec)
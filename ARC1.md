# TEI schema

## Description
a schema should be produced and maintained with ROMA for id values, autority lists and restricted values for types e.g.

## Notes


* some info will only use manuscripts ids and produce separate files
* some info will be with the TEXT, not with the manuscript
* for people and places and index, update files to use full value. normalization should be performed first on the abbreviations (get distinct values out of it and compare to list in EAE see [DAT22](DAT22) and [DAT23](DAT23)

* a `date` in `origDate` is always needed
* binding/@contemporary needs an extra =partly
* add fol in values for citedRange/@unit
* `xml:id` compulsory in `TEI` items in `collation` (q\d+), handNote (h\d+), msPart (p\d+), msItem(i\d+), msDesc (always=ms), binding (always=binding), colophon (always=colophon), decoNote (d\d+), items in additions (a\d+) o (e\d+), items in ab[@subtype=dividers] (div\d+)
* require `@corresp` for `placeName`, `persName`, `title`, `repository`, `material`, `condition`, `term`, `decoNote[type=‘bindingMaterial’]/material` 
* types for `ref` mspart | author | place | item | hand | quire 
* in `locus` require `@target` or `@from`. optional `@to` and `@n`
* `title/@type` has values complete | incomplete
* `msItem/listBibl/@type` has values mss
* in `layout/dimension/@rend` allow multiple values. values are pricked | ruled
* `dim/@unit` has value mm|leaf|quire
* `dim/@type` has value intercolumn|top|bottom|right|left|outer|margin
* `layout/ab/@type` has value ruling|pricking|punctuation|cruces|CruxAnsata|ChiRho
* `layout/ab/@subtype` has value pattern|usage|executed|dividers
* `decoNote/@type` has value frame | miniature
* `decoNote` must contain `locus`
* `origin` must contain `origDate` 
* `origDate` can take a `@type` with value editor|mss|literature
* `particDesc/listPerson/person` takes a `role` with three possible values scribe|donor|other

 


## Implementation

[ODD](https://github.com/SChAth/schema/blob/master/tei-betamesaheft.xml)
[Schema](https://github.com/SChAth/schema/blob/master/tei-betamesaheft.rng)
beside the above points, the schema has been enriched to allow outcompletion of most attributes and can be extended and improved.

## Progress

Syriaca and Ecodices Schema validation to be added

* test variants on ecodices schema and file structure to cover all cases as there
e.g. http://www.e-codices.unifr.ch/xml/tei_published/ubb-F-IX-0002_HAN.xml
http://www.e-codices.unifr.ch/en/description/ubb/F-IX-0002/HAN

see links in separate file

[back to list](spec)
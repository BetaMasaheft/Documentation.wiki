# IDs and URIs structure

## Description

## Notes
### ids 
IDS have a prefix, a numeric value and a quick identification string e.g. PRS10001Waldmei
In the XML files
* manuscript Structure and cesuras should be represented and identified in the `msDesc``msPart` `msItem` `msItemStruct`
* `@xml:id` can be used on each element and values could follow Andrist et al. 2013
* with `locus` to specify the pages `@from` and `@to` whenever possible so the full structure is navigable also from search views
  * `@from` and `@to` should be used with stable values
* using this markup should allow grouping of different types of production units

### URIs
on the easy and clear model of syriaca.org

* www.betmes.de/index
* www.betmes.de/mss (catalogue)
* www.betmes.de/works (clavis)
* www.betmes.de/persons  
* www.betmes.de/places (gazetteer)
* www.betmes.de/ms/BVat1
* www.betmes.de/ms/BVat1#ms_i3 (points to a content item)
* www.betmes.de/ms/BVat1#h1 (points to a specific hand)
* www.betmes.de/ms/BVat1#q1 (points to a quire)
* www.betmes.de/work/1234
* www.betmes.de/work/1234
* www.betmes.de/place/1234
* www.betmes.de/person/1234
* www.betmes.de/auth/AcquisitionNote

also the following should be possible views
* www.betmes.de/catalogue/BL
* www.betmes.de/date/1567
* www.betmes.de/catalogue/BL (a place type institution name)
* www.betmes.de/saint/1234 (a persons id)
* www.betmes.de/bibliography (will present a print out from the Zotero API)

hypothetically ids could be

IDS as LIT1001Homili should be reduced to their numeric value for the url

appending /tei will return the full source code

## Implementation
view calls and url organization file

## Prerequisites
model view framework
ids for each entity

[back to list](spec)
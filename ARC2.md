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
??
* gazeteer.ScA.de 
* canon.ScA.de 
* manuscripts.ScA.de 
* prosopography.ScA.de 
* bibliography.ScA.de

hypothetically ids could be

* gazeteer.ScA.de/place/1 
* canon.ScA.de/work/1 
* canon.ScA.de/LIT1001Homili 
* canon.ScA.de/1 namespaced cScA:0001 or something similar 
* prosopography.ScA.de/PRS1002Aaron


## Implementation
view calls and url organization file

## Prerequisites
model view framework
ids for each entity

[back to list](spec)
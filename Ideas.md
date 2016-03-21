A few ideas to initiate project

# Frameworks
1. eXist DB
2. Django
3. both

# Data Architecture
* manuscript Structure and cesuras should be represented and identified in the `msDesc``msPart` `msItem` `msItemStruct`
* `@xml:id` can be used on each element and values could follow Andrist et al. 2013
* with `locus` to specify the pages `@from` and `@to` whenever possible so the full structure is navigable also from search views
  * `@from` and `@to` should be used with stable values
* using this markup should allow grouping of different types of production units

## Schema
a schema should be produced and maintained with ROMA for id values, autority lists and restricted values for types e.g.


# Data Entry
* Oxygen (catalogue record / text)
* online form (places and people)

## import and export
* EMML
* geoJson
* CIDOC-CRM

# Project Structure
* `title`, always carries `@xml:id` which is a DTS:URN from a canon of works
   * e.g. dts:urn:ethio:authorID:workID:manuscriptID = dts:urn:ethio:GärimaTaffärä:LIT1005AbbaTa:00012
   * substructure references will resolve to pages of a manuscript
* the `TEI/@xml:id` will be the manuscript main id
* msItem etc. `@xml:id`s will have a derivate syntax to form the
* places `@xml:id` will point to place records
* person `@xml:id` will point to person records
* repository `@xml:id` will point back to corpus (perhaps rather a `@target` here to point to corpus record
* title grouping will return or point to a canon file of works with work descriptions
* lists of copyists, hands, donors will be extracted from manuscripts, and person's records in results views

# Design
* work-list.xml -- TEI corpus for each monastry
   * x:include `teiheader`from relevant manuscripts
   * naming of ids of manuscripts will follow on the monastry id structure
* auth list, gazetteer, people, texts lists with collection of individual files

## url design
gazeteer.ScA.de
canon.ScA.de
manuscripts.ScA.de
prosopography.ScA.de
bibliography.ScA.de

hypothetically ids could be

gazeteer.ScA.de/place/1
canon.ScA.de/work/1
canon.ScA.de/LIT1001Homili
canon.ScA.de/1 namespaced cScA:0001 or somthing similar
prosopography.ScA.de/PRS1002Aaron

## Data
* corpus 
   * manuscript
* places
* person
* image
* biblio 
* vocabulary

## Main views

SEE PROJECT DESCRIPTION
* Manuscript
   * all info in catalogue record
   * links to other entities referred to
* Corpus
   * list of manuscript
   * description of institution
* Person 
   * connection to manuscripts 
   * places related to person
   * specific info on person
* Place
   * manuscripts related to place
   * people related to place
   * other resources linked to place
* Text
   * in which manuscripts it is contained
   * in which kinds of units
   * to which people it connects
   * map of distribution of versions through time
* Biblio
   * show in which records the bibliographic record is pointed to with type

## Maps

## Search
* index separate items for complex searches


# Interactions
# [User stories](stories)
[upgrade](exist-upgrade-process)
# Workflow

| ID   | Name | [Users](users) | [Priority](priority) | [Status](status) |
| ------------- | ------------- |------------- |------------- |------------- |
| [WFL2](WFL2)| Guidelines for cataloguers | Team | 1|DONE|
| [WFL3](WFL3)| Oxygen Annotated Template | Team | 1|DONE|
| [WFL4](WFL4)| Data Entry Control | Team | 1|DONE|
| [WFL5](WFL5)| Post processing of entered Data | Dev | 1|DONE|
| [WFL6](WFL6)| Workflow description | Team | 1|DONE|
| [WFL7](WFL7)| Test Transformation for non XML content check | Team | 1|DONE|
| [WFL8](WFL8)| Unified combining OpenType Font | Team | 1|PROGRESS|
| [WFL9](WFL9)| Editing for guest users (collaboration) | Guest | 4||


# Application requirements

![general app architecture](https://docs.google.com/drawings/d/1foldEj36gSHVJkZNAV6JdwE3OTCeQTI2vQkb54ew6uU/pub?w=1440&h=1080)


| ID   | Name | [Users](users) | [Priority](priority) | [Status](status) |
| ------------- | ------------- |------------- |------------- |------------- |
| [APP1](APP1)| Login | Team | 1|PROGRESS|
| [APP2](APP2)| Create and save Data | Team | 1|DONE|
| [APP3](APP3)| Update and save existing Data | Team | 1|DONE|
| [APP4](APP4)| Lookup ids and Authority files of items in edit mode | Team | 3||
| [APP5](APP5)| Compare draft and published status | Team | 4||
| [APP6](APP6)| Public API | Team, Extra | 5|PROGRESS|
| [APP7](APP7)| Print PDF | Generic | 5||
| [APP8](APP8)| Print EPUB | Generic | 5||
| [APP9](APP9)| Cite record as publication | Generic | 4|PROGRESS|
| [APP10](APP10)| Register Account | Generic | 5||
| [APP11](APP11)| Save results to personal account | Generic | 5||
| [APP12](APP12)| Retrive results from personal account | Generic | 5||
| [APP13](APP13)| Add notes to records | Generic | 5||
| [APP14](APP14)| Treebanking annotation | Team | 5||
| [APP15](APP15)| Align Transcription and Translation Text | Team | 5||
| [APP16](APP16)| Edit Text Critical Edition from Manuscript Transcription | Team | 5||
| [APP17](APP17)| Annotate images and align portions to text | Team | 5||
| [APP18](APP18)| Review and vet submitted contents before publication | Team | 3||
| [APP19](APP19)| Report bugs | Team | 1|Done|
| [APP20](APP20)| Report uncatalogued data | Generic | 2||
| [APP21](APP21)| Data Languages | Team | 1|Done|
| [APP22](APP22)| View/Download source file for record | General | 1|Done|
| [APP23](APP23)| Connection to other catalogues | General | 1|Progress|

## Server

| ID   | Name | [Users](users) | [Priority](priority) | [Status](status) |
| ------------- | ------------- |------------- |------------- |------------- |
| [SER1](SER1)| Analyze and find best server for production | Team | 1|DONE|
| [SER2](SER2)| Setup server for production | Team | 2|DONE|
| [SER3](SER3)| Make server IIIF ready (LORIS) | Team | 3|Progress|

## Architecture

| ID   | Name | [Users](users) | [Priority](priority) | [Status](status) |
| ------------- | ------------- |------------- |------------- |------------- |
| [ARC1](ARC1)| TEI editing schema | Team | 1|DONE|
| [ARC2](ARC2)| IDs and URIs structure | Team | 1|DONE|
| [ARC3](ARC3)| Models design | Team | 1|PROGRESS|
| [ARC4](ARC4)| Validating Forms | Team | 1|Progress|
| [ARC5](ARC5)| Alignment of Authority lists | Team | 3||
| [ARC6](ARC6)| TEI schema | Team | 1|PROGRESS|

## Functional requirements

### Search
| ID   | Name | [Users](users) | [Priority](priority) | [Status](status) |
| ------------- | ------------- |------------- |------------- |------------- |
| [SRC1](SRC1)| Full Text Search (simple search) | General | 1|done|
| [SRC2](SRC2)| Help menus for search | General | 4|Done|
| [SRC2](SRC2)| Ignore Diacritics | General | 4|done|
| [SRC4](SRC4)| Advanced Search | General | 1|done|
| [SRC5](SRC5)| Filter searches | General | 2|Done|
| [SRC6](SRC6)| Facets in results lists | General | 5|Done|
| [SRC7](SRC7)| Related Results | General | 3|done|
| [SRC8](SRC8)| Switch Keyboard for string search | General | 1|done|
| [SRC9](SRC9)| Export Results list | General | 1||
| [SRC10](SRC10)| Search from Map | General | 1|Progress|
| [SRC11](SRC11)| Save queries | General | 1||
| [SRC12](SRC12)| search transcription and find fidel | General | 3||

### Browse (views)
| ID   | Name | [Users](users) | [Priority](priority) | [Status](status) |
| ------------- | ------------- |------------- |------------- |------------- |
| [NAV1](NAV1)| Catalogue Browsing | Generic | 1|done|
| [NAV2](NAV2)| Catalogue List View | Generic | 1|done|
| [NAV3](NAV3)| Catalogue Record View | Generic | 1|done|
| [NAV4](NAV4)| Places Browsing | Generic | 1|done|
| [NAV5](NAV5)| Places List View (gazetteer) | Generic | 1|done|
| [NAV6](NAV6)| Place Record View | Generic | 1|done|
| [NAV7](NAV7)| People Browsing | Generic | 1|done|
| [NAV8](NAV8)| People List View (Onomasticon) | Generic | 1|done|
| [NAV9a](NAV9a)| Person Record View | Generic | 1|done|
| [NAV10](NAV10)| Images Browsing | Generic | 1||
| [NAV11](NAV11)| Images List View | Generic | 1||
| [NAV12](NAV12)| Image Record View | Generic | 1|Progress|
| [NAV13](NAV13)| Auth. List Browsing | Generic | 1||
| [NAV14](NAV14)| Auth. List List View | Generic | 1||
| [NAV15](NAV15)| Auth. List Record View | Generic | 1||
| [NAV16](NAV16)| Work/Narrative Browsing | Generic | 1|done|
| [NAV17](NAV17)| Work/Narrative List View (clavis) | Generic | 1|done|
| [NAV17.1](NAV17.1)| use numeric value in ids as generic value for a text in the CLAVIS view | Generic | 1|done|
| [NAV18](NAV18)| Work/Narrative Record View | Generic | 1|done|
| [NAV19](NAV19)| Institution Browsing | Generic | 1|done|
| [NAV20](NAV20)| Institution List View | Generic | 1|done|
| [NAV21](NAV21)| Institution Record View | Generic | 1|done|
| [NAV22](NAV22)| Browse Catalogue by Title | Generic | 2|done|
| [NAV23](NAV23)| Browse Catalogue by Author | Generic | 2|done|
| [NAV24](NAV24)| Browse Catalogue by Toponym | Generic | 2|done|
| [NAV25](NAV25)| Browse Catalogue by Date | Generic | 2|done|
| [NAV26](NAV26)| Browse Catalogue by object characteristics | Generic | 3|done|
| [NAV27](NAV27)| Visualize graph or related entities | Generic | 3|done|
| [NAV27](NAV27)| Visualize graph and related entities in item | Generic | 3|DONE|
| [NAV28](NAV28)| Show related resources from other projects | Generic | 4|progress|
| [NAV29](NAV29)| View Full Bibliography | Generic | 3|done|
| [NAV30](NAV30)| Results list view | General | 1|done|


## Design (GUI)

| ID   | Name | [Users](users) | [Priority](priority) | [Status](status) |
| ------------- | ------------- |------------- |------------- |------------- |
| [GUI1](GUI1)| CSS definition | Generic | 1|PROGRESS|
| [GUI2](GUI2)| Interaction | Generic | 3||
| [GUI3](GUI3)| Index | Generic | 1||
| [GUI4](GUI4)| Navigation | Generic | 1||
| [GUI5](GUI5)| Data Entry | Team | 1||
| [GUI6](GUI6)| Project specific Map Layers | Generic | 5|progress|
| [GUI7](GUI7)| Mouse Over Named Entity popups | Generic | 1|PROGRESS|
| [GUI8](GUI8)| Visualize parallel versions of complex works | Generic | 1||
| [GUI9](GUI9)| General Timeline | Generic | 1|DONE|
| [GUI10](GUI10)| Images Viewer | Generic | 1|PROGRESS|
| [GUI11](GUI11)| Map Viewer | Generic | 1|DONE|
| [GUI12](GUI12)| Add Ludulfus and TITUS for use in exist-db css | Team | 3||
| [GUI13](GUI13)| Use numeric values only for Display of ids and urls | Team | 3|DONE|
| [GUI14](GUI14)| Manuscript Viewer | Generic | 1|PROGRESS|
| [GUI15](GUI15)| Collation Viewer | Generic | 1|DONE|

## Data Management

| ID   | Name | [Users](users) | [Priority](priority) | [Status](status) |
| ------------- | ------------- |------------- |------------- |------------- |
| [DAT1](DAT1)| Bibliography | Team | 1|DONE|
| [DAT2](DAT2)| Authority lists in TEI | Team | 1|DONE|
| [DAT3](DAT3)| Collections Architecture | Team | 2|PROGRESS|
| [DAT4](DAT4)| Exports of files in XML, JSON | Team | 3|PROGRESS|
| [DAT5](DAT5)| Avoid record duplication with duplicate suggestion tools | Team | 4||
| [DAT6](DAT6)| Anchor images to parts of transcription | Team | 5||
| [DAT7](DAT7)| Anchor images to page numbers | Team | 5||
| [DAT8](DAT8)| Import data from other catalogues | Team | 5|PROGRESS|
| [DAT9](DAT9)| Extract data from digitized printed catalogues | Team | 1|PROGRESS|
| [DAT11](DAT11)| Expose Pelagios places annotations | Team | 5|PROGRESS|
| [DAT12](DAT12)| Expose SNAP:DRNG places annotations | Team | 5||
| [DAT13](DAT13)| Expose GODOT dates and periods annotations | Team | 5||
| [DAT14](DAT14)| Expose PROV text reuse annotations | Team | 5||
| [DAT15](DAT15)| Include data in print publications | Team | 5||
| [DAT16](DAT16)| Canonical DTS-URN citation scheme for texts | Team | 3|PROGRESS|
| [DAT17](DAT17)| Align transcriptions from different manuscripts of a work | Team | 5||
| [DAT18](DAT18)| Expose Images in IIIF | Team | 2||
| [DAT19](DAT19)| Export Mycore data to TEI | Team | 1|DONE|
| [DAT20](DAT20)| Export Mycore geo data to geoJSON | Team | 1|PROGRESS|
| [DAT21](DAT21)| Export geo data to geoJSON Pleiades Schema | Team | 1|PROGRESS|
| [DAT22](DAT22)| Abbreviations from EAE | Team | 1|DONE|
| [DAT23](DAT23)| Typologies abbreviations from EAE | Team | 1|DONE|
| [DAT24](DAT24)| Classical Text Editor TEI export | Team | 1||
| [DAT25](DAT25)| Import Taxonomies from myCore | Team | 1|DONE|
| [DAT26](DAT26)| Automatic update of Translitterations | Team | 5|DONE|
| [DAT27](DAT27)| CIDOC Serialization | Team | 5||
| [DAT28](DAT28)| get data from linked resources, as VIAF, GEONAMES, etc. | Team | 5|Progress|
| [DAT29](DAT29)| IslHornAfr integration | Team | 5|Progress|
| [DAT30](DAT30)| PAThs Collaboration | Team | 3|Progress|
| [DAT31](DAT31)| Imports TraCES texts in BM as TEI | Team | 1|Progress|

## Dictionary and Lemmatization

| ID   | Name | [Users](users) | [Priority](priority) | [Status](status) |
| ------------- | ------------- |------------- |------------- |------------- |
| [DIC1](DIC1)| Browse and Search Dillmann in a web app | center | |done|
| [DIC2](DIC2)| edit Dillmanns record and save | center | |progress|
| [DIC3](DIC3)| Dillmann dictionary data format | center | |done|
| [DIC4](DIC4)| link citations in Dillmann's lexicon to text | center | |done|
| [DIC5](DIC5)| Browse Dillmann's lexicon by citation in entry | center | |done|
| [DIC6](DIC6)| extract information from different languages | center | |done|
| [DIC7](DIC7)| align new geez english lexicon to dillmann | center | ||
| [DIC8](DIC8)| view morphological analysis of searched term in dictionary | center | ||
| [DIC9](DIC9)| from a given root input show all the schema as in betmarduto syriac tool | center | ||
| [DIC10](DIC10)| show all occurrences of all the realization of a given lemma in BM corpus | center | |progress|
| [DIC11](DIC11)| link geez text in Beta Masaheft to dictionary word by word | center | ||
| [DIC12](DIC12)| for dic11, function to guess dictionary lemma based on string | center | ||


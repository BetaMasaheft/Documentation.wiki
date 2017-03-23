# IslHornAfr integration

we describe here the process of integration of data from IslHornAfr database postgre database to BM.

## workflow

* licensing and attribution to be defined

IslHornAfr team will:

* serve an XML version of the data in TEI according to the guidance and mappings below
   * a list of available entities by type
   * a record for each entity
  this should ideally be via a public api or as a view of the data as XML with a stable uri
* link from its public records to BM

BM team will:

* harvest regularly the data served from IslHornAfr
* disambiguate entities such as persons and places
* store the data in GIT with other project data
* provide access to the data via the BM app.

## entities

* [manuscripts](IHAmanuscripts)
* [works](IHAworks)
* [places](IHAplaces)
* [persons](IHApersons)

## roadmap

* [list of correspondences](https://docs.google.com/spreadsheets/d/1MU7LeR_Q7zHh3JO5xBV2rxsNXXmH6uoCIlSLkSvPEN0/edit#gid=819070794) of the list used for references and relations in IHA need to be mapped to realtions names. for relations like spiritual disciple of properties need to be searched or minted 

## meetings

|date | theme | participants | place|
|--- | --- | --- | ---|
|21.3.2017 | [Initial meeting](islhorafrmeeting1minutes) | Liuzzo, Petrone | Hamburg |
|23.3.2017 | mappings | Liuzzo, Petrone | Hamburg |

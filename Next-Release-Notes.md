- next release: 2.5
- Freeze starts: Monday **5 February 2018 at 12.00**
- Apps down: Monday Afternoon and Tuesday Morning.
- Official Release date: (after testing complete): **9 February 2018**.

***

## notes for the process

- restore rdf from local backup
- The release of the new Dillmann app version must recover DATA an new-id.xml FROM the current online version on data freeze. 

## previous BM releases
- [notes for 2.2](https://github.com/BetaMasaheft/BetMas/commit/55eb31f56acebc25cecad6e7e99bf59d783ccc5b)
- [notes for 2.3](https://github.com/BetaMasaheft/BetMas/commit/a8df70ed2ddb9a60deb2c209123485ddc4abab0f) |  [release 2.3 milestone](https://github.com/BetaMasaheft/Documentation/milestone/10)
- [notes for 2.4](https://github.com/BetaMasaheft/BetMas/commit/ad55a6303e5c907a897d911fa23b39f531b5ef0e) | [release 2.4 milestone](https://github.com/BetaMasaheft/Documentation/milestone/11)

## release notes Dillmann
[release 2.6 milestone](https://github.com/BetaMasaheft/Dillmann/milestone/1)

- fixed config.xql with missing http version specification
- updated tutorial
- updated guidelines with list of pos values and templates for new
- fixed susanne name where it was sususanne
- fixed highlighing function to replace also " when used for a phrase search
- a bug introduces when adding the functions to change permissions to newly created files has been fixed in save-new-entry.xql
- permissions.xql updated to set correct permissions on next-id.xml. this should be run just after installing the package
- closed #173 
- a new function fo:zoteroCit() has been added to tei2fo.xql to call the API and get a json response including the formatted citation according to the HLCES style.
- added log, logging functions, user view and function to call the logging, the user view and the lists of items 
- new biblio.js now using query to citation on zotero api instead of inner logic
- allDillmann.xql produces a single pdf with all entries, title and general bibliography. restricted to dba and added to permissions setting list
- new permission.xql with all frequently failing permissions sets.
- NewBiblio.js changed to not print unit for bibliographic citations and to take correct data-range
- app:item and app:showitem updated to have as a main sense title the source and the language only in the info box
-blocked permissions to use alldillmann.xql
- sorting in user view changed to take the most recent change by the user
- in templates/edit.html now jquery is imported (allows the keyboard to display at the centre of the text area
- Andreas does not receive any notification from the app upon his request
- log.xqm modified to produce a new log file each day. **guest actions not to be logged anymore**
- REVERTED: attestations.js changed to search with or without ፡ in BM. ተውሳክ and ተውሳክ፡ so that also ተውሳክ ፡ will be found **THIS CHANGE CAUSED REST.xql in bm to hang on forever leaving at each access to a lexicon page a db process running**

## release notes BM
[release 2.5 milestone](https://github.com/BetaMasaheft/Documentation/milestone/12)

- added back the tick as option for aleph and ayn
- fixed some missing http version specifications
- updated place.xql and app.xqm moving all places functions to places.xql and changing the response content type to text/turtle validated with http://peripleo.no5.at/validator
- updated geoJson for places and institutions. not to impact on the live app I have done this on the local version but with the latest data. the places had to be done in eXide because the proxy did not allow for that much data probably. 
- all.xql has been hotfixed for #678. a function has been added that limits the number of options passed to the lucene query to the maximum fitting the total string length of 4000 
- indexes have been added to collection.xconf for decoNote and for the main TEI record to speed up list views
- a function has been added to show the terms inside a specific decoNote[@type='miniature'] which is also an Art Theme (AT)
- added range index index for faith type
- updated query in authority file list view (list.xql) to use range indexes and search also in ref[@type='authFile']
- moved miniture keys to side navbar in main rel box
- tei2fo now prints also the main contents of authority files, including art themes
- tei2fo indents the bibliography
- a new function fo:zoteroCit() has been added to tei2fo.xql to call the API and get a json response including the formatted citation according to the HLCES style.
- new biblio.js now using query to citation on zotero api instead of inner logic
- resources.xql updated to offer in the decoration list also a filter for ArtThemes distinct from that of keywords the path also updated later to include the variable
- VARIAsmall.xsl has been updated to add a paragraph inside the list items and render the 
- the controller has been updated to deal with AT* files as well and the local:prefix function has been changed to consider only the first two letters ( in facts they are enough)
- ref.xsl has been updated to print a / in the href before the id
- added template to match lists of types to auth.xsl
- resources.xql updated to include in the results a thumbnail of the decoration (if marked and if images are available) also added two input boxes and updated the search to search into text of legends and other text in gez into the descriptions
- added lucene text index on foreign
- apprest, app, item.xqm updated to change the list in modal for the manuscripts from one institutions into a link to the institutions list view.
- added print out of editionStmt in web and pdf view
- there is now a rdf subdirectory with some files and a xslrdf folder with the test transformation from xml to rdf
- a module has been added to produce pelagios dumps
- Jonas added to schema and to editors functions
- updated origin.xsl and provenance.xsl
- list.xql and apprest.xql updated for #696. two more parameters have been added, clavistype and clavisID, which are used to build another piece of query (for which there is an index)
- added index for ptr and ptr/@target for issue #664
- added index to idno and added  it to list of default elements to be searched by string query
- added new restxq module called ids.xql to call list of used ids organized by repository and collection
- major collection.xconf clean up. removed several unused indexes added whitespace analyzer for fields with a lot of geez
- iiif.xqm, app.xqm, apprest.xqm and viewer.xqm have all been modified to host EMIP metadata and images
- log.xqm modified to produce a new log file each day **NO MORE LOGGING FOR GUEST**
- user view to check collection instead of log file for information
- lookup.js changed to look for a check and search either within the title or lookup an id. the form in newentry.html and as.html has also been changed to have a select instead of a datalist and the checkbox. a javascript line makes sure that the other option is always unchecked.
- a new module clavisUpdate.xql has been added to the edit folder which will receive data from the PATHs/CMCL matching page. The matching form is made with a templating html page clavismatching.html, which calls two functions app:worksforclavis and app:worksclavis which produce a paginated list of work records excluding IHA. the user can either enter text in an input field or use one of the available titles and will prompt the CMCLlookup.js script which will direct a query to the PATHs API (thanks to Julian Bogdiani for that) and retrive data to populate a form, which can be checked, edited and finally submitted to the module
- added print out of clavis bibliography to Work.xsl template
- the gitsync* modules have all been restructured 
     1. to use fn:parse-json instead of the module xqjson and related functions. 
     2. to modularize the effort. now one gitsync.xqm module has all the functions which do the update, modification, deletion. the functions had to be modified to accept any item and to take a new parameter holding the collection in question. this meant removing at least 7 copies of the same function, removing the use of the module and splitting in a better way the code. The crypto module is thus called by each collection gitsync file, with its correct token, but then all these redirect to the central gitsync.xqm module where the fun happens and the http and validation module are loaded
- some xslt modules in exist 3.6.1 had to be modified to contain a xhtml namespace declaraion
- gitsync.xqm now validates to the schema directly on github. the schema hook is on only to keep the schema there for documentation purposes
- added RDF data and SPARQL querying support via https://github.com/ljo/exist-sparql and interface, see issue https://github.com/BetaMasaheft/Documentation/issues/675
- updated titles.xql and coordinates.xql not to use the xqjson module
- added pelagios logo in footer
- places.xql module updated to render TimeSpan with begin and end, not just TimeStamp with when.
- rest.xql api:search updated with a new parameter homophones with a boolean value to avoid passing the query string to all:substitutions
- a new module has been added to allow printing to a pdf multiple entries from list views. the pagination includes a button, which calls a js script opening the module and passing to it the ids as parameters. printSelection.xql then uses the templates of Aethiopica and the structure of the bm export to print results to one pdf with a table of contents
- added to nginx.conf 
location /rest/ {
            proxy_pass http://localhost:8080/exist/rest/apps/;
        }
location /rdf/ {
            proxy_pass http://localhost:8080/exist/rest/rdf/;
        }
- removed from nginx locations all proxy_cache off; statements
- testing the package for point 7 of the release process, after extracting the data collection, from local version I had to
    - remove timeline.xql and timeline.html
    - remove xqjson module from exist and remove last remaining call to it from annotations.xql 
    - update view.xql not to import timeline.xql
    - rebuild with ant
- loaded first bunch of transformed rdf to rdf collection in db and indexed.
- removed further calls to xqjson from modules
- the package tested locally and installed successfully got stuck on the server on upload through package manager. second attempt made without data and without timeline
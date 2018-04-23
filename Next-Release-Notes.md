- next BM and Dillmann release: 2.6
- Freeze starts: Thursday **26 April 2018 at 12.00**
- Apps down: Thursday Afternoon to Monday Morning.
- Official Release date: (after testing complete): **30 April 2018**.

***

## notes for the process

- transform all data to RDF
- reupload EMIP, EMML, IHA, EMA
- change the backup configuration: it is too often sending the db into read-only. 6 backups are enough to fill up the space available. it is the only backup place for Dillmann.... 
at https://exist-db.org/exist/apps/doc/backup.xml
it looks like it could be enough to point this to /media/add/backups
`````
<!-- the output directory. paths are relative to the data dir -->
    <parameter name="output" value="export"/>
`````
- restore rdf from local backup
- restore logs from the online version of the app
- The release of the new Dillmann app version must recover DATA an new-id.xml FROM the current online version on data freeze. 
- upgrade to Exist-db 4.0.1 if available


## previous BM releases
- [notes for 2.2](https://github.com/BetaMasaheft/BetMas/commit/55eb31f56acebc25cecad6e7e99bf59d783ccc5b)
- [notes for 2.3](https://github.com/BetaMasaheft/BetMas/commit/a8df70ed2ddb9a60deb2c209123485ddc4abab0f) |  [release 2.3 milestone](https://github.com/BetaMasaheft/Documentation/milestone/10)
- [notes for 2.4](https://github.com/BetaMasaheft/BetMas/commit/ad55a6303e5c907a897d911fa23b39f531b5ef0e) | [release 2.4 milestone](https://github.com/BetaMasaheft/Documentation/milestone/11)
- [notes for 2.5](https://github.com/BetaMasaheft/BetMas/commit/258f518266a0d8aea3c782c4e54dd3c7ac86ab92) | [release 2.5 milestone](https://github.com/BetaMasaheft/Documentation/milestone/12)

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
- notifications have been restricted to system admin on insistent request by the editors not to be bothered with messages they do not even have to read.
- app.xql, edit.xql, save-new-entry.xql, delete.xql, delete-confirmation.xql, diff.js all updated to notify the editors only on the will of the contributor. delete.js has also been created to react on the delete confirmation.
- latestchanges.html updated to list changes and allow to filter by type
- save-new-entry has been edited as it was sending to the log function a parameter with the wrong id.
- rest search function updated to search * instead of only . and allow a full search in any element as in the app
- attestations.js updated to add separator to lemma and prev next arrow
- videas.js updated to exclude from searches commas, brakets, etc.

## release notes BM
[release 3.0 milestone](https://github.com/BetaMasaheft/Documentation/milestone/13)
- updated config.xql, apprest.xql, tei2fo.xql and item.xql with newly assigned DOI for Beta Masaheft
- updated and validated institutions-geojson.js
- reverted changes to gitsync.xql which did not allow it to save the rdf. the message in the hook is wrong, but the function works
- added sparqlRest.xql module with call that retrives the versions given a version or the main entry and return the text
- the divEdition.xsl has been modified to have also this button version. Clicking this will send a call to a new module sparqlRest.xql taking the id and the xml:id of the chapter and returning the results of a sparql query to the data returning a union of the version of the current id and the texts it is a version of. this guarantees that both calling it from the main record or from a version all releted texts are returned. versions.js than takes this input and produces a div for each version with its title, references and source.
- the functions getting the names or the initial of the editors have been scorporated into a module editors.xqm called by modules using one of those functions
- the function getting the table of values and ids from wikidata has been scorporated into a module wikitable.xqm called by modules using this function
- created index.js and split functions app:count, app:latest, app:academics, responsible for the ages it took to load the page, into rest functions in rest.xql leaving the html to the new js module.
- modified style.css to enlarge logos in footer, restiled nav:footer
- added range indexes on ref@corresp, ref@target, relation@mutual 
- removed calls to item:sameRole from the item:persSameRole function
- limited the lookup for secondary relations in api:relNodes. only secondary relations with less than 10 connected id will be shown and also the institutions relations are omitted.
- modified api:role (/BetMas/api/hasrole/{$role}) because some values in the new datasets where making those calls impossible: [. != 'PRS0476IHA'][. != 'PRS0204IHA']. I have asked Michele Petrone if it is really possible that they have both donated 1774 manuscripts. I hope not and there is then a problem in the IHA transformation
- samerole.js is now used by analytic item view to process in two steps requests for other people with the same role and for where this is stated
- also personswithrole.js has been updated to use the same logic and return quicker a list with hits and then allow the user to query for the ones he is interested in.
- rest.xql has now a new query to return only the items of which a person is declared having a role
- updated apidoc.html
- three new functions in resources.xql support search of the binding descriptions which is displayed by bindings.html and redirected to from the /bindings url by the controller
- sparql.html now uses it own template loading d3sparql.js for the visualization of the results, which are now taken from an handmade json serialization of the SPARQL XML results
- huge timeline and huge relation graphs have been killed. both the html and the module have been removed
- I fixed my stupidity in titles.js, where I was sending a call to the api for each element, even if this was there 200 times = 200calls. now the script first builds a list of ids and then runs the call once for each distinct id and updates all the matching elements
- updated collection.xconf to have xs:date typed indexes also on origDate, birth, death and floruit, which had no such index.
- added facets to some selectors using range:index-keys-for-field but this returns a total of documents FOR THE WHOLE DATA, not just for the current selection of data.
- updated as.html with facets
- collation.xsl updated to test for cases where there is an even number of leaves and an odd number of stubs, which is impossible. collation1.xsl updated to deal with more than 2 added leaves.
- new script hypothesis.js with script updated from the ETT work of last year to send a call to the hypothes.is api. modified also item.xqm for the button and apprest.xqm for the reference to the script
- apprest:relentitiestable modified to print a http link instead of a bm link. additional functoin apprest:decidelink added
- text.xsl, divEdition.xsl and versions.js, as well as style.css updated for parallel version
- added corpora folder to data for EMA cooperation
- added in resources.xqm lists:listadditions(), lists:addRes(), lists:additionsform() and updated additions.html
- added in authority-files subfolder interpretation for seg/@ana values from EMA
- added in collection.xconf range indexes for seg/@ana, item/@xml:id, full text on seg and ignor seg inline (for q index)
- added sample bnfet152 file 
- added values for type to title from EMA
- added values for note/@type from EMA
- item.xql modified for corpus view (/corpus)
- a new button show attestations has been added to all main xslt templates
- clicking the above mentioned button loads all attestations from a new function stored in rest.xql which uses whatpointshere functions and prints out several informations as requested from Wion, Valieva and Karlsson
- allattestations.js is the script responsable for the output
- styles have been updated
- the new view for corpus implements now a colouring function for seg with @ana as in Wion presentation
- added rest function to call parallel diplomatique segments
- new page diplomatique.html will show occurrences of a given type of seg/@ana for comparison
- for the above functions app:interpretationSegments(), app:diplomatiqueforms(), app:diplomatiqueResults() have been added to app.xql 
- added rule to schema discouraging the use of roleName outside of a persName
- added language filter to additions list view
- added button to use sparqletable.xsl for the sparql results (OPTIONALS are apparently not handled by d3sparql.js)
- updated the data2rdf to fix mistake in the transformation (P80_beginning instead of P80_end)
- added 404 response to config.xql
- modified data2rdf to provide better modeling with uris for every meaningful part
- a new data.js renders a table as in la synthax du codex
- a new graph view hosts a force graph and table view of a manuscript
- two new js scripts will print a table and a force graph with the SdC triples
- collationstep1.xsl logic in variable leaf3 entirely revised on the sample of the complex structure of GAet7
- removed white space analyzer, which was unsuccessfully introduced for the numbers and gve the problem of the punctuation not being ignored
- added draft notification in PDF
- changed publisher statement everywhere
- citations and bibliography order now the authors according to the number of change elements entered
- several cosmetic changes to the XSLTs
- RDFa added for msitems (test, not sure it is of any use)
- data2rdf.xsl completely reworked to include much more SdC and CIDOC-CRM
- added traces folder, xslt transformation to convert TEI from geta to div type edition for Beta Masaheft, added repo and webhook to update repo
- the work view has additional informations (e.g. the clavis id, which was missing!) especially in the computedWitnesses box, where also placement, eventually title and msItem id are displayed
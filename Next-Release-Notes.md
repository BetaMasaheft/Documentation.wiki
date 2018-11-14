- next BM and Dillmann release: 3.1
- Freeze starts: Thursday **15 November 2018 at 12.00**
- Apps down: Thursday Afternoon to Monday Morning.
- Official Release date: (after testing complete): **19 November 2018**. Due to inspection in the week after

***

## notes for the process

- restore logs from the online version of the app
- The release of the new Dillmann app version must recover DATA an new-id.xml FROM the current online version on data freeze. 
- upgrade to newest stable eXist-db


## previous BM releases
- [notes for 2.2](https://github.com/BetaMasaheft/BetMas/commit/55eb31f56acebc25cecad6e7e99bf59d783ccc5b)
- [notes for 2.3](https://github.com/BetaMasaheft/BetMas/commit/a8df70ed2ddb9a60deb2c209123485ddc4abab0f) |  [release 2.3 milestone](https://github.com/BetaMasaheft/Documentation/milestone/10)
- [notes for 2.4](https://github.com/BetaMasaheft/BetMas/commit/ad55a6303e5c907a897d911fa23b39f531b5ef0e) | [release 2.4 milestone](https://github.com/BetaMasaheft/Documentation/milestone/11)
- [notes for 2.5](https://github.com/BetaMasaheft/BetMas/commit/258f518266a0d8aea3c782c4e54dd3c7ac86ab92) | [release 2.5 milestone](https://github.com/BetaMasaheft/Documentation/milestone/12)
- [notes for 3.0](https://github.com/BetaMasaheft/BetMas/commit/bbd4ea098d684df938be12258ec52f27df49b110) | [release 3.0 milestone](https://github.com/BetaMasaheft/Documentation/milestone/13)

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
- added bibliography search

## release notes BM
[release 3.1 milestone](https://github.com/BetaMasaheft/Documentation/milestone/14)
- app:ListQueryParam() updated to make special query for tabots
- titles:printsubtitle and printTitleID updated to deal as REST.xql with the titles with ids of a work
- tei2string function updated to deal in much better way with anchors used inside ref. based on the name of the element where the id is found, the script will apply different behaviours to print a label
- several changes introduced to the xslt transformations already uploaded live
- updated SdCtable.js, sparql.html, graph view in item.xql and rest.xql to provide enrichment for SdC table
- upgraded to exist 4.1, had to change the catalague view, as the : in the query was not fine, modified list.xql, apprest.xql apprest:listrest()
- updated decoration list query to use range indexes
- cleaned up resources.xql
- fixed regex conversion problem in places.xql, I was getting an error about the regex at line 423.
- optimized catalogues list view into a table with count of the entries referring to that bibliographic record
- there is a new module used by compare.xql and list.xql which produces using google developer charts some graphic from the data in the selection, it is called charts.xql
- the list search has been restructured has also the as.html search filters to take a specific contex, thus fixing the wrong facets.
- new functions for the search filters have been added on the model of the ones used by as.html, which allow to call via a rest function stored in a new module search.xql the different filters. These all take a parameter context, which forced me to change the logic of all the form filters to have this parameter, which makes sense because in this way the results and the factes are always relative to the context
- added many more graphs to chart.xqm and to the SNAPGraph.js
- fixed printselected.xql to say draft
- fixed namespaces in certainty module
- fixed handling of birth and death in the RDF transformation previously invalidating queries with invalid data
- all list views updated with filters for searches and facets.
- charts also have periodization as in project definitions
- a new api function returns html with organized list of role attestations
- a new rest function has been added to pick up quotations of passages with a ref[@cRef]. a script quotations.js calls this from the text view to print the list of existing quotations for that passage
- there is a new image viewer in the edition text page view which takes the information from manifests of witnesses and shows them below the text and translation.
- list views now also have a name filter which searches only in the elements which contain primary labels. This highly increases the usability of the list views.
- added links from work and work list to Voyant Tools
- pdf rendering improved for witnessess and bibliography
- apparatus renders also notes
- handling of alternative identification of places
- div[edition] without any child div is now treated like the div[textpart]
- text view fixes, for witnesses, containers and placeNames
- added void.xql module with calls which link the various rdf types
- added <link> to all items view pointing to RDF representation
- place annotations for pelagios and in RDF adjusted
- updated data2rdf
- added linked data documentation
- updated with imports the ontology
- made collation service visible while running collatex in background
- added support for Trismegistos identifiers
-  updated nginx.conf which was not logging at all. now access.log and error.log exist and are written. 
 filter out all the php calls which appeared in exist.log. I added this 

`location ~ \.php$ {`
  `access_log /path/to/log/nginx_deny.log name_log;`
  `deny all;`
`}`
I also added a blockips.conf file to the nginx.conf with a list of these ips.

I also updated my iptables and I set nginx following these instructions
https://www.buildersociety.com/threads/block-unwanted-bots-on-apache-nginx-constantly-updated.1898/

Removing from the list github, and archive.org to allow communicatio with github as well as crawling from archive.

- I have changed placeNames/void and the single manuscripts and works requests so that with a slightly bigger void, with one entry for each annotated thing, there could be less stress on places.xql for the large annotation files which are produced with /placeNames/works/all and /placeName/manuscripts/all. I also updated the functions to return consistent results and moved away from titles:printTitleID in favour of titles:printTitleMainID
- subjects keywords now include in the graph view the breakdown by period and flow chart
- a new module LitFlowRest.xql returns a page with a list of Subject Keywords which can be selected (also multiple) to produce the Literature Flow charts
- restored missing maps (I had wrongly purged a leafleat library)
- deleted from system collection some old stuff from Summer School and OEDUC. huge indexes probably will lighten the application
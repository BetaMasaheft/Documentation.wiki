## notes for the process
**To Do** during release of 2.3
for the release process
- restart exist and add new variables in yajws
- update to exist db 3.5.0. The update in the same location where exist sits now should ask at the install if data should be preserved. given all the backing up described, the install should also behave like that in haedless system. Try not deleting the directory or making a copy of the data directory somewhere else and point the exist installation to that, so that apps, indexes, updates need not to be done (unless for the new releases of the apps, which perhaps could also be uploaded without data)

## release notes

- updated gitsyncschema.xql tu use the environment variable
- updated all functions needing admin login to use environment variables.
- #610 : a module apidocumentation.xql uses rest:resource-function and provides the list of available patterns. without examples. apidoc.html has been updated to include this and call the function apidoc:iiif to show this result. The module has been added to view.xql
- #609 closed
- #608 closed. required editing divEdition.xsl and resp.xsl to update list of cataloguers, and especially resp.js This script adds in the content of the tooltip on gaps and other edition phenomena names which are collected in a separate hidden div and populated with a query to the api. the resp.js queries need to wait for those to have finished. thus now the script uses the event ajaxStop. in resp.js also the other *Resp classes handling has been made better and the code has been optimized and commented to explain what is happening.
- added fonts ludolfus, titus and coranica in preparation for pdf print (APP7, APP8)
- #607 added to controller.xql the redirection to tei2fo, added to itemRestViewOptions the link to the pdf, added app:pdflink to app.xql added to config.xql the functions to call fonts requiered by tei2fo.xql. 
- #607 now tei2fo.xql produces an initial draft print out with TOC of the msItems, full bibliography in all citations, citation, revision. no further development will be done until proper specification is provided.
- post.xsl, producing the expanded TEI has been fixed after a report from Dorothea via skype. the template matching t:editor/@key has been modified to act generally on t:editor, copy, apply templates and then populate the element with the previous logic. I also added a universal copy to the template working on material, which was missing universal copy
- updated apidoc.html to specify the usage of white space and AND after email from Cristina.
- item:RestTabot and item:RestAdditions have been modified to show nothing if no related results are shown
- added Bootstrap flatly theme
- deleted BetMas:entityMap and fixed coord:getCoord to invert coordinates entered in our data
- #611, #612 removed transliteration directory and betterzotero.html from BetMas. removed from resources zoterobetter.js, transliterator.js, transcribe.js and moved to separate repositories. created github pages mini websites renaming the html index and fixing the links to the script and css
- created https://betamasaheft.github.io/bibliography/
- created https://betamasaheft.github.io/transliteration/
- added page to guidelines with some notes on schema updates
- #605 closed 
- #604 closed 
- #586 closed placeInstit.xsl, the main XSL template producing the body of the item view for places and institutions was changed to omit in most of the possible cases the print out of "other information". This section was for sure added at some point for element `note`s present somewhere and not visualized. it would be good to check...
- #617 closed. added a function in app.xqm which enters the input element and replaced the element in as.html. in this way the url parameter can be used to sets the value of the input and thus the input element is empty when initially no query has been made, but then takes its value from the url parameter
- the hlz Citation styles have been updated closing several related issues. they still have to be accepted in the main repository but as soon as they will changes will take effect on BM as well.
- #602 closed. placeInstit.xsl has been freed of all the admin information chunk calling the place.xsl template. item:RestNav has been modified to produce one more box in the left navigation sidebar with the admin information. this reproduces the same logic of place.xsl in a new xquery function called item:AdminLocTable
- testing #602 I realized that no relations where shown by apprest:namedentities relations for any of the administrative places. I have edited apprest:WhatPointsHere to look also into settlement, region and country and I have fixed apprest:AnyReferences which was passing a single resource instead of a collection to the query function (which was therefore finding nothing) 
- testin #602 I realized also that the see also section was not working for places. I then changed the selector generated in item.xqm item:RestSeeAlso() to split each administrative position and corrected rest.xql to search the correct element.
- #432 closed. the new function local:validateAndconfirm() in each gitsync*.xql module will be called on storing of a new file or update of an existing file. if the file is not stored it will be validate anyway, but additionally an email will be sent to the committer with the error report
- #593 closed
- #591 closed
- closed some other minute issues as per mileston
- added a second function titles:printTitleMainID($id, $c) dove si puo specificare di cercare solo in una delle collections. In questo si evita nell'usare la funzione con Authority files di incorrere in errori dovuti al fatto che gli stessi termini sono utilizzati come id di parti di testi (e.g. Homily, Prayers)
- the keywords view, was useless since there is the authority-files/list view. At the same time the link to the authority-files list view was hidden. now under keywords  in resources a list to the authority-files/view list is provided. this closes #580 . in resources.xql list:keywords has been deleted also the controller.xql has been updated
- closed #574
- closed #572. updated guidelines. added a template in VARIAsmall.xsl to transform cit in "text"
- closed #532. Style.css has been updated with a rule for .contentItem 
- close #384. The calendar template uses now the generated-id(node()) function instead of mere generate-id and can thus be called in a separate named template. in this way the hidden divs used for the popup are kept at the bottom of the page but also correctly called on click on the calendar icon.
- closed #420 now the as does not use lookup.js anymore. the app:query function accepts a new parameter xmlid which will add to the query an optimized [contains(@xml:id, $xmlid)] query part
- cardo font added for greek in pdf output
- analytics.js added to templates using the controller.xql
- support for polygons added to coordinates.xql and maps.xql
- locus.xsl has been updated to support entering idno/@facs as in ESkae011.xml and formatting the links to tiles accordingly
- changes to person.xsl and origin.xsl where a template has been added with mode noP to print the dates in the main person view
- added indexable documentation for the function, so that they can be indexed and searched by the Xquery function documentation module 
- added rule in schema to prevent use of locus inside desc for items in additions list
- modified post.xsl to output expanded versions of @facs
- places.xql should now return correct KML
- #632 closed. persons.xslt changed to print also content of note inside person directly
- in rest.xql two functions have been added which will be of general usefulness, inspired on the processing logic of tei2fo.xql. api:teipart() retrives in a `fragment` element a part of the tei file, e.g. a single node. api:teiNode2string() transforms into string text a single part of a tei file, e.g. a single node which contains many references to persons, places etc. 
- in a new module tei2string.xqm a new function string:tei2string() is defined. it takes a node as argument and loops through each element it contains. if it matches one of the definitions it does that, otherways checkes inside it. This actually reproduces the logic of the apply-templates function in  xslt.
- places.xql geojson file production has been updated both for FeatureCollections and Features, validating with http://geojsonlint.com/. Descriptions will use now the above to have consistent text 
- changed map to use only geojson from static files generated from api call. there
- style updated for new map
- header of page.html template updated
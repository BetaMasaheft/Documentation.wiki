- Freeze starts: Thursday **16 November 2017 at 12.00**
- Apps down: Thursday Afternoon and Friday Morning.
- Official Release date: (after testing complete): **20 November**.

***

## notes for the process
**To Do** during release of 2.4
for the release process
- [update to exist db 3.5.0.](https://github.com/BetaMasaheft/Documentation/wiki/exist-upgrade-process)

## previous releases
- [notes for 2.2](https://github.com/BetaMasaheft/BetMas/commit/55eb31f56acebc25cecad6e7e99bf59d783ccc5b)
- [notes for 2.3](https://github.com/BetaMasaheft/BetMas/commit/a8df70ed2ddb9a60deb2c209123485ddc4abab0f) |  [release 2.3 milestone](https://github.com/BetaMasaheft/Documentation/milestone/10)

## release notes 
[release 2.4 milestone](https://github.com/BetaMasaheft/Documentation/milestone/11)
- new module added with the three commands used to create an account
- gitsync*.xql had a bug in the email selector. it should be now fixed, by changing `let $committerEmail := $commits/descendant::*/*:pair[@name = "committer"]/*:pair[@name = "email"]/text()` to `let $committerEmail := $commits/descendant::*/*:pair[@name = "committer"]/*:pair[@name = "email"][1]/text()` in all occurrences. This was hot fixed already in the live app.
- the keyword index in the as.html page using the template search.html was still pointing to keywords, now it goes to the authority list. hot fixed on live app
- removed index.xql rest module, unused.
- removed map.xql module, now unused.
- while working on #622 Sybilla has found a bug in the git-sync institution xql, which caused the files to be added by the script into the main folder ignoring the new collection. this has been hot fixed and copied to the dev app.
- added style for .userpanel
- new restxq view user.xql displays data from change element and logentrys in bm-log.xml
- iiif.xql and viewer.xql updated to include hotfix on live app for collection manifest and digivat lib manuscript viewer
- nginx.conf updated for mapping iipsrv/iipsrv.fcgi?IIIF=/media/ ONLY to iiif not /media/add/images as previously.]
- images moved from media/add/images to the /media/HLZ3/TIFF folder
- see https://github.com/BetaMasaheft/Documentation/wiki/SER3
- all files mentioned in #600 have been copied to TIFF folder
- hot fixed  #646
- right click on images in the mirador viewer has been prevented entirely by disallawing the event in the mirador.js script. This is already live
- as noted by Andreas for the Lexicon app, the homophone substitutions were performed once for all. a new functions performs the substitutions one by one, returning a huge list of all possible combinations. [all:repl()]( https://github.com/BetaMasaheft/Dillmann/issues/171)
- fixed tei2fo.xql not getting to TEI/@type for the collection url in the citation on title page
- nginx.conf has been modified has documented [here](http://iipimage.sourceforge.net/documentation/images/#watermarking) with the following variables for watermarking of images
 WATERMARKTIFF '/media/add/images/watermark.tif' where this file is the BM logo reduced to 256 px length, WATERMARK_PROBABILITY 0.5 and WATERMARK_OPACITY 0.5
- while adding test to xql and adding more documentation for functions, two functions have been moved to the dts module which still await implementation.
- save-new-entry now also changes mode and group attribution to the newly created file
- schema, app.xqm, editorKeys.xsl, save-new-entry.xql updated to include Jacopo and Sibylla
- authority file auth.xsl and list.xql option for authority-files have also both been updated following discussion with Jacopo
- titles.js and titles.xsl have been changed to use the clavis API call in the rest module and print beside the title also the clavis id of each text.
- resources.xql and decoration.html have been radically modified to support the specification requested by @gnisci . There is now a filter by type and one can select persons, titles, keywords occuring within the decoNote element
- app:keywords has been changed to print the list as in the taxonomy with optgroups
- the direct filter in as.html for specific manuscripts has been removed. selecting an institutions will produce the manuscripts selector for those manuscripts only. more than one institution can be called. 
- a rest function for a simplified list based on collection has been made which returns only id and titles.
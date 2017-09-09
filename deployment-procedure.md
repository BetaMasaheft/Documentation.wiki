The apps can be packaged in two ways
- in exide with application/download
- in exide with application/syncronize and then ant on the destination directory in the server [TEI Publisher has a page about it](http://teipublisher.com/exist/apps/tei-publisher/doc/documentation.xml?root=2.4.2.2.14.15&odd=documentation.odd&view=div)

1. Issues are tagged with a release number and are resolved in the local version.
1. all changes made should be recorded in notes to be published with the release of the code 
1. Thoroughly test the new app, download it, remove it and reload it in the local version before closing the new candidate release
2. This version is then uploaded in place of the previous version of the app on the server
    1. save the current online version in the app backups
    2. trigger a backup
    3. remove the current app from package manager
    4. install the new release of the app from package manager
    5. check that the system/repo contains the xar files. this is needed by xsl-fo transforms to retrive fonts
    6. open and modify of a space the rest modules to update the rest queries registry
3. The update happens on Monday morning, but not every monday, only when significant change justifies a new release
   1. After importing the newly updated app, data needs to be synced with git, because the local app does not receive the data, only the live version in the case of BetMas. 
   1. The gez-en lexicon needs the latest data in the live app to be saved. this can be retrived from the latest backup or backed up before substituting the old app.
 
Changes will not be seen in the live app until the new release happens.

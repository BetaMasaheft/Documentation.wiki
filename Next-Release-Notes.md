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
- the new module log.xqm contains at the moment two functions which add log entries in the collection log file bm-log.xml. Each of these log records registers the users, the type of the log and the url or relevant path.
    - users are always obtained with xmldb:get-current-user()
    - types are: 
         - **page** for all pages using templates.xql, and actually use the function stored in app.xqm app:logging() 
         - **error** for requests landing on the error.xqm module
         - **query** for queries regardless if they come from simple or advanced search
         - **Xpath** for the xpath function built by the app:query() function
         - **Xpath query** for the xpath function built by the app:xquerypath() function
         - the restxq module name (REST, iiif, item, list, viewer, dts)
    - no error logging as yet been added.
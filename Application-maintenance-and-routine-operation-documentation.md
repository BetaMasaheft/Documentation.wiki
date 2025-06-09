### restarting server short procedure 
**updated in January 2022 after changes to set up**

Only restart the server if nothing else works or if you have done a server OS update or upgrade

ssh into the virtual server 
e.g.

```
ssh bmadmin@betamasaheft2.aai.uni-hamburg.de
```

stop exist 
````
sudo systemctl stop exist-db
````

wait that it finishes.

switch to the data repository (currently `media/add/exist/exist2/data`) and delete all .`log` and .`lck `files.

Then you can either restart exist-db 
````
sudo systemctl start exist-db
````
or restart the server by running `sudo reboot`.

wait a minute and then ssh again.

check with `top` what is running

you should see existdb and fusekirunner. Both these and the image server launch on reboot

Control+C to exit top view and proceed mounting the external disk

`````
sudo mount -t cifs //fs-s-nas01.rrz.uni-hamburg.de/gw-aai-hlz-bm /media/aai-hlz-bm -o username=bas5357,dom=UNI-HAMBURG.DE,uid=1000,gid=1000,file_mode=0600,dir_mode=0700,noperm,vers=3.0,sec=ntlmv2i

`````

you will be asked password of server for sudo and password of the B Kennung used to connect (in this case Pietro's is bas5357)

To start Collatex you need to run tomcat, which includes it. Unfortunately the service for this does not currently work.

Run 

```
sudo /home/linuxbrew/.linuxbrew/Cellar/tomcat@9/9.0.56_1/bin/catalina start
```

At this stage you should see fuseki with a green dot at the top right at https://betamasaheft.eu/fuseki and the collatex interface at https://betamasaheft.eu/collatex

Once exist finishes starting up and eventually reindexing you will see a down usage up to 0.3 % in top open monex to check 

http://betamasaheft.eu:8080/exist/apps/monex/index.html 

and log in with admin account and password


usually after this has happened I do a bit of navigation of the heavier pages (long lists, etc.) to "warm up" java and store frequent queries to the server cache (set in nginx).


should the image server not work it can be restarted running

```
sudo systemctl start iipimage
```

### Files not updated

If a file which you merged in GitHub does not seem to be 
- check the webhooks of the repository. This can be done by going to settings and then clicking on the left webhook.
- click the tab "recent deliveries" and you will see for each action a report of how the server responded. 
- even if it is green, it does not mean that the server responded correctly. Open the Response tab and check the message.
- similarly, a red flag is not necessarily a bad sign, it may simply be that the db is taking longer to do its job than the time of reply expected by GitHub. 
- This message should replicate in most cases notifications which made their way to you also via email.

Note that the GitSync file need to contain the administration password and to be able to fetch the environment variables from the server. Thus they are not part of the release data and only reside into the database on the server 

In most cases, fixing the problem with a normal procedure and PR will redo all what is needed for you. 
If activity on GitHub continued while the server was unresponsive you may want to use the redeliver function and go through from the point of break and redeliver each payload up to the current time, to bring back in sync the db.
If the gitsync module refuses for some reason to do its job you can still upload files manually using exide.  

If you are redelivering payload to see what is going on, having also monex and the logs open to see what is going on will help find out the issue.

### Changing static pages (ending with .html)

While most pages are generated from the HTML, many others are static. To change them use exide, the IDE which is shipped with exist. This can be accessed at http://betamasaheft.eu:8080/exist/apps/eXide/index.html using the admin passwords provided to team members. Navigate on the left pane to /db/apps/BetMasWeb, the static html files are directly into that directory, e.g. index.html.

Please, note that the repository BetMas containing the application data is NOT synced with the database as instead the data is.

Use of exide is documented by exist-db. Use their documentation and communication channels.

You will also see that a connection with the database can be established from oXygen. Using the administrator credential you have you can follow instructions available for setting this up with the dedicated wizard. https://www.oxygenxml.com/doc/versions/24.0/ug-editor/topics/how-to-exist.html Note that you will be editing files directly in the database in this way. It is quite easy to mistake one file for the other since you may have the same data on your machine, so, pay attention. You can use the oxygen connection also to upload or export data from the db.

### Backup

Because many things (Dillmann Data, Traces, annotations, logs, lists, etc.) are updated only in the database, you want to back it up regularly.
- open the dashboard of exist on the server from a browser
- log in
- click on the launcher on the left on backup
- select zip, do not select incremental unless you know what you are doing with it
- trigger backup
- wait

this takes some time and is better done at times when not many users are online, e.g. early morning in the EU = late night in the US

- download the zipped backup 
- store it somewhere safe.

Sometimes the only way to resolve issues is restoring from backup. You definitely want a recent one. 
Be careful: to use the backup to restore you need to know the credential of the user which did the backup. I suggest to do the backup always with the general admin account and always restore using that account, hence the same password.

### Adding a user
Typically a new user does not need an account on the database. You need instead to make sure it is accounted for in the data.
- update the schema with the initials and full name in the places where other names occur
- compile the RNG and push to master the new schema version
- open eXide and edit the file /db/apps/lists/editors.xml adding the same initials and full name

An account on the database is only needed for creating record in the application, and this in turn is only strictly necessary for Works. Given this, and that creating record in the app requires to follow additional steps to keep the app and data in sync, consider really carefully if it is needed. If it is, open dashboard and user manager and add a new user. Add this user to the Cataloguers and Editors groups.

### Batch changes to data
In rare and mostly avoidable cases, you may want to change many files in one go. There is a limit to how much and how many files can be synced from GitHub and unless that limitation is removed, you will have in such cases to work around. 

If you have to change more than  a couple hundred files and in many different subcollections, consider waiting a release, so the changes will be made when refreshing the entire dataset in the application.

Otherwise, here are the steps to be taken

1. turn of the webhook, by going to settings, opening the webhook and unticking the activate button
2. merge your PR. The db will not even get to know.
3. open exide, go to File menu and click Manage, navigate to the BetMasData collection

OR

3. open you db connection in oxygen
Selectively upload the changed files in BetMasData in their correct position (the structure is the same as in GitHub)

4. Once all the changed files have been stored in this collection, they need to be expanded to become available for other. 
5. Open from BetMasService the module makeExpand
6. change the path in the collection function to the collection containing the changed files
7. execute the script (either in exide or in oxygen)

This operation does not
- update lists
- update bibliography
- update RDF

These are all things which are done when merging and syncing and when doing a release, hence, consider carefully if you cannot either split in many manageable PRs or wait for a release to do the changes. 

### Names / Titles not updated
Sometimes you will encounter things like "No item: ... " This are the fallback of the function producing the titles. This function in all cases will try first to look into a list, so the likelihood that it has found the faulty title there is high. To do this small fix

- open exide or oxygen and navigate to /db/apps/lists
- open the list with the group of names having troubles.
- search for the relevant record: for example one which contains "No item: ..." 
- delete the line without name for the id which is not showing
- save the file

Next time any page containing that identifier will be called, and need to print the correct title the database will not find a listed title, will then try to compute it newly and update the list. 
Effect of this is, the first time you load that page, as it updated you may see a blank, all following times it will be fine.
So, it is useful if you keep the page showing the error open, so you can immediately reload it twice and see if the problem was solved.
You can also edit the list with the correct name to avoid this one-time blank.
You can use the occasion to remove all wrongly computed names/titles so that each of these will be recomputed next time it is needed.

If the list with the title is  updated again with an error, then also the function producing the title has failed and got to the fallback. It is likely an issue in the encoding. Fix that and proceed again as described above.

### OLDER DOCUMENTATION 
#### restart eXist
new server
````
sudo systemctl start exist-db
````

````
sudo systemctl stop exist-db
````


old server
````
sudo service eXist-db stop
````

````
sudo service eXist-db status
````

````
sudo service eXist-db start
````

exist resides in /media/add/exist/exist
where /media/add/exist is owned by the existdb user and the exist directory in it is the cloned github repository at the 4.5 tag at the moment.

This has been built using ./build.sh and the conf.xml and wrapper.conf of yajsw have been copied over
note the wrapper.app.user has been uncommented in yajsw in the wrapper to use existdb user, before running the installDeamon.sh 

### reboot
if you reboot, 
````
sudo reboot
````
exist will restart automatically

### Image server
##### new server

Now systemd has a service set up this way, so no need to spawn anymore, on reboot iipimage server is launched by the user iipimagerunner (owner of the entire iipimage-server data folder).

##### Old server

you need at the moment also to restart the IIP image server 

check with printenv that the WATERMARK variables are there, if not set them

`````
export WATERMARK=/media/add/images/watermarkbw.tif
export WATERMARK_PROBABILITY=0.2
export WATERMARK_OPACITY=0.2
export MAX_CVT=2500
export MAX_IMAGE_CACHE_SIZE=5
`````

then spawn the fcgi process (start the iipimage server)

````
spawn-fcgi -f /usr/lib/iipimage-server/iipsrv.fcgi -a 127.0.0.1 -p 9000
````


### mount external disk with images
Then to mount the disk where the images actually are (HLZ/Ethio-Spare3)

````
sudo mount -t cifs //VSHLZ3.nds.uni-hamburg.de/HLZ3 /media/HLZ3 -o username=fonv565,uid=1000,gid=1000,file_mode=0600,dir_mode=0700,noperm,vers=2.0,sec=ntlmv2i
````
to mount the new drive

`````
sudo mount -t cifs //fs-s-nas01.rrz.uni-hamburg.de/gw-aai-hlz-bm /media/aai-hlz-bm -o username=bas5357,dom=UNI-HAMBURG.DE,uid=1000,gid=1000,file_mode=0600,dir_mode=0700,noperm,vers=3.0,sec=ntlmv2i

`````

### start fuseki
You then need to start tomcat and Fuseki within it.

````
export PATH=$PATH:$JENA_HOME/bin
````
move to the location of tomcat (cd $TOMCAT_H) and run with sudo

````
bin/catalina start
````


### start collatex
#### new server
because this is also installed as a war in tomcat, starting tomcat starts this as well

#### old server
Additionally to start Collatex in background and make the collation service available, run the following

````
nohup java -jar collatex-tools-1.7.1.jar --http &
````
then close the terminal to terminate nohup. the process should be running in background and this can be checked by 
sshing again in and running

````
ps -ef
````


### troubles

to restart exist it might be simply a metter of rebooting the server, because the deamon is used as far as I understand.

Sometimes it breaks and complains it cannot find anymore the template module. This has been fixed in the past by  reindexing all the db as follows.

`````
cd /etc/exist/bin
sudo ./client.sh -i -c /db -u AdminUN -P AdminPassword
`````

## exist does not start anymore

make a copy of the wrapper.conf and conf.xml files.

`````
sudo service eXist-db stop
`````
and eventually if still there are running processes, 

`````
sudo kill -9 <PID>
`````
with exist shut down make sure all is "clean"

do an [Emergency backup](https://exist-db.org/exist/apps/doc/upgrading.xml)

`````
java -jar start.jar org.exist.backup.ExportMain -x -z
`````

to upgrade to new binary compatible exist I should be able in media add just to checkuot the new tagged branch and then run build.sh and restart
install wrapper with the new user 

`````
git fetch --tags
Git checkout exist4.6.1 (whatever the name of the tag is)
`````

change to existdb user 

`````
sudo -su existdb
`````
change user to run exist db on server to existdb (password is same as remote disk)

change to the directory where exist is installed

`````
sudo media/add/exist/exist
`````

the exist user should run the installation and the restore (without sudo) so the zip file needs to be changed of owner. 

move the backup to /media/add/exist
`````
sudo chown existdb:existdb full000.zip
`````
then 
`````
cd /media/add/exist/exist
`````
and restore (with exist shut down)
`````
bin/backup.sh -u admin  -P BACKUPPASSWORD -r /media/add/exist/full20190509-0500.zip -ouri=xmldb:exist:///db
`````

in wrapper also wrapper.app.user needs to be changed


## upgrading, long story made short, more details below
follow steps here: https://exist-db.org/exist/apps/doc/upgrading.xml with the only variation that it is useful to actually copy on a side together with the data directory also the conf.xml and the wrapper.conf so that they don't need to be edited later.

or

- make sure you have a recent backup
- remove the old install
- reinstal from the .jar exist 
- instal the daemon and start it
- use the package manager to install apps
- restored security and config in /db/system from the command line
- update permissions to access files and modules 
- reindexed each collection with the restored configuration
- close eXide to external users

### available space
running `dh -f` will tell you how much space is available.
on 17.7.2017 a new hard disk with 100GB for backups and test images has been installed. In case this will need to be done again, once the disk has been added by RRZ, partition and format following these instructions
- https://www.tecmint.com/fdisk-commands-to-manage-linux-disk-partitions/
- https://help.ubuntu.com/community/InstallingANewHardDrive and https://help.ubuntu.com/community/UsingUUID

on 11.01.2023 the /media/add disk space has been increased from 100GB to 200GB. To increase the disk space the following commmands are necessary:
`````
$ sudo rescan-scsi-bus 
(this rescans the space available; rebooting also does)
$ sudo growpart /dev/sdb 1
(this increases the partition to the available space)
$ sudo rescan-scsi-bus
(rescan may be helpful)
$ sudo partprobe /dev/sdb1
(to inform the kernel of the new table, possibly only needed for new partitions, but just in case)
$ sudo lsblk
(check the size)
$ sudo resize2fs /dev/sdb1
(adjust the file system to the new size)
`````

alternatively
`````
Parted /dev/sdb
-> resizepart
-> 1
 
resize2fs /dev/sdb1
`````

### backup setup
there are regular backups triggered from conf.xml which are saved on the server and .xar which are downloaded occasionally (after major changes). full backups in zip are also saved on pietro local computer.

   `````xml
<job type="system" class="org.exist.storage.ConsistencyCheckTask"
    cron-trigger="0 0 5 * * ?">
    <!-- the output directory. paths are relative to the data dir -->
    <parameter name="output" value="/media/add/backups"/>
    <parameter name="zip" value="yes"/>
    <parameter name="backup" value="yes"/>
    <parameter name="incremental" value="yes"/>
        <parameter name="incremental-check" value="no"/>
 <parameter name="max" value="4"/>
</job>
   `````
[cron-trigger](http://www.quartz-scheduler.org/documentation/quartz-2.x/tutorials/crontrigger.html)
 is currently set to fire at 5:00 every day and do an incremental backup. 
Every four incremental it will do a full backup, which means a full backup every 4 days. 
A full backup takes at the moment more or less 500Mb (due to the presence of the .xar files in system/repo/), which means that the space available on the main disk will be over very quickly.
Therefore weekly the /webapp/WEB-INF/data/export directory needs to be cleaned.
`crontab` has a job as follows to move every week all the files in this directory to the additional hard disk with 100GB space at /media/add

    0 4 * * 1 mv /etc/exist/webapp/WEB-INF/data/export/* /media/add/backups/

running

    crontab -l 

will make sure this job is there. There is [no need for sudo in the cron job](https://askubuntu.com/questions/173924/how-to-run-a-cron-job-using-the-sudo-command). 

But this does not work, so the above setting has been changed to save the backups directly to /media/add/backups

## take the occasion to also upgrade the server!
````
sudo apt-get update
sudo apt-get upgrade
sudo unattended-upgrade
sudo reboot
````

# upgrading to a new release
## preparation
* backup apps and collection.conf. 
* trigger a zip backup from dashboard
* save this to local machine
* run 
````
sudo mv /etc/exist/webapp/WEB-INF/data/export/* /media/add/backups/

`````
* if you need the content of the latest backup run
````
unzip /media/add/backups/THELATESTBACKUP.zip -d /etc/ExistBackupDATEOFTHEBACKUP
````

if dashboard does not work but exist is running, use to backup the following command
`````
sudo bin/backup.sh -u Admin -p admin-password -b /db -d /etc/nameofdirectory
`````


## install JAVA and eXist-db
* upgrade to required JAVA version 
* stop exist if running
* run 

````
cd exist
sudo ./build.sh clean-all
````
* navigate to exist directory and run `sudo rm -r exist` to remove all the old exist, data included.

## install the newly released exist-db
### from bintray:
* cd to media/add/installs
* `sudo wget "url to the lateste exist release .jar"`
* create exist directory /etc/exist
* run `sudo java -jar NAMEOFTHEDOWNLOADED.jar`
* select /etc/exist as landing for the install
* set admin password twice
* follow instructions here http://exist-db.org/exist/apps/doc/quickstart.xml
* set environment variables in /yajsw/conf/wrapper.conf
````
$ sudo nano tools/yajsw/conf/wrapper.conf
````
these are set with the following syntax in this file [doc](http://yajsw.sourceforge.net/Migrating%20from%20JSW.html):
`wrapper.app.env.path = c:\\temp` you need to set:

* wrapper.app.env.GITTOKEN=VALUE
* wrapper.app.env.GIT_SECRETi=VALUE
* wrapper.app.env.GIT_SECRETa=VALUE
* wrapper.app.env.GIT_SECRETpl=VALUE
* wrapper.app.env.GIT_SECRETp=VALUE
* wrapper.app.env.GIT_SECRETw=VALUE
* wrapper.app.env.GIT_SECRETms=VALUE
* wrapper.app.env.GIT_SECRETn=VALUE

the token will need to be regenerated and copied here, while it is better to set the new value for the secrets here and before saving the file in nano, make sure you copied them in each repo


* install deamon to run as a service

````
$ sudo tools/yajsw/bin/installDaemon.sh
````
* answer n when prompted

* start deamon to run as a service

````
$ sudo tools/yajsw/bin/startDaemon.sh
````

### from git (but why with such frequent releases?)
* clone a new exist master from http 
````
  $ git clone https://github.com/eXist-db/exist.git
  $ cd exist
  $ git checkout master
````
* build adding the prepended variable JAVA_HOME 
* echo the variable `echo JAVA_HOME`

````
$ sudo JAVA_HOME="/usr/local/java/jdk1.8.0_131" ./build.sh
````

* set environment variables in /yajsw/conf/wrapper.conf
````
$ sudo nano tools/yajsw/conf/wrapper.conf
````
these are set with the following syntax in this file [doc](http://yajsw.sourceforge.net/Migrating%20from%20JSW.html):
`wrapper.app.env.path = c:\\temp` you need to set:

* wrapper.app.env.GITTOKEN=VALUE
* wrapper.app.env.GIT_SECRETi=VALUE
* wrapper.app.env.GIT_SECRETa=VALUE
* wrapper.app.env.GIT_SECRETpl=VALUE
* wrapper.app.env.GIT_SECRETp=VALUE
* wrapper.app.env.GIT_SECRETw=VALUE
* wrapper.app.env.GIT_SECRETms=VALUE
* wrapper.app.env.GIT_SECRETn=VALUE

the token will need to be regenerated and copied here, while it is better to set the new value for the secrets here and before saving the file in nano, make sure you copied them in each repo
There is a file on pietros computer called wrapper variables with the latest used values

* set java min heap to 512 and max to 4096

* install deamon to run as a service

````
$ sudo tools/yajsw/bin/installDaemon.sh
````
* answer n when prompted


## then in both cases
You now have exist running, it just lacks the apps!

* open package manager in dashboard (it might take sometime the first time)
* import packages
    * [exist-sparql](https://github.com/ljo/exist-sparql)
    * [expath](http://exist-db.org/exist/apps/public-repo/packages/expath-crypto-exist-lib.html?eXist-db-min-version=2.3.0)
* create new admin account (if not Pietro, you will need to change password where used)
* open eXide and the eXide app, modify configuration.xml to disallow any other user from running code there
````xml
<configuration>
    <restrictions execute-query="no" guest="no">
        <!-- 
            Documentation: http://exist-db.org/exist/apps/eXide/docs/doc.html
            Disallow access to certain collections. When using this,
            you always (!) want to deny access to the eXide collection as
            well.
        -->
        <!--deny collection="/db/apps/eXide"/-->
    </restrictions>
</configuration>
`````

### restore users
this has proved quick, but otfen faulty. better to run users.xql and do all account anew. if something goes wrong people who care will complain.

`````
sudo bin/backup.sh -u admin -p adminPass -P adminpassofbackup -r /etc/ExistBackupDATE/db/system/security/__contents__.xml
`````

### install apps from .XAR
* import apps from .XAR 
   * BetMas (in app backups)
   * Gez-en (in app backups)
   * EAGLE ids (on desktop, and emails to trismegistos)
   * OEDUc (in EpiDoc git repo)
* import collection.conf files

#### alternatively import apps from backup
import one by one. MAKE SURE TO POINT TO THE CORRECT BACKUP!
`````
sudo bin/backup.sh -u admin -p adminPass -P adminpassofbackup -r /etc/ExistBackupDATE/db/system/config/__contents__.xml
`````
and then import configuration
`````
sudo bin/backup.sh -u admin -p adminPass -P adminpassofbackup -r /etc/ExistBackupDATE/db/system/config/__contents__.xml
`````


alternatively, before restarting eXist a restore can be done with 
`````
sudo bin/backup.sh -u admin -p adminPass -P adminpassofbackup -r /media/add/backups/full00000.zip -ouri=xmldb:exist:///db
`````
faster than restoring with database on






## setup steps
* index all collections with reindex files in each admin folder
* set up regular backups, following this instructions: http://exist-db.org/exist/apps/doc/backup.xml with the instruction as above under backup.
* use BetMas/admin/users.xql and BetMas/admin/permissions.xql to create accounts and set correct permissions to modules and collections. this sets the users also for dict
* test git sync
* update restxq.register either by running the admin/registerRESTXQ.xql or opening, modify and store the modules. check that they have been registered with `rest:resource-functions` which will list all available RESTXQ functions.

* set conf.xml to use 1024M cache and nodesbuffer -1
````
$ sudo nano conf.xml
````
````xml
<db-connection cacheSize="1024M" checkMaxCacheSize="true" collectionCache="64M" database="native"
        files="webapp/WEB-INF/data" pageSize="4096" nodesBuffer="1000" cacheShrinkThreshold="10000"
        doc-ids="default" minDiskSpace="1024M">
```` 

* start exist with deamon to run as a service

````
$ sudo tools/yajsw/bin/startDaemon.sh

````

## restore notes from May 2019

After exist 4.5 crashed I tried to simply restart and it would not. I had a full backup from the same morning. Some processes where continuing and restarted when I tried to start newly the database. I then decided to reinstall exist and to take the occasion to upgrade to 4.6.1. I had a note from a conversation on this list suggesting to upgrade JDK and so I upgraded from oracle java 8 131 to OpenJDK 11. 
I initially tried to simply checkout the git tag for the release and then build again, but was not able to do so, and only when I had already opted out of that I discovered that the error was in my wrapper.conf. I installed the package from the jar file and tried to start it as it was with YAJWS. I had some success so that I could see  Monex, dashboard and other friends. So I repeated this newly and in the sequence I did the following

- installing exist4.6.1 from .jar 
- restoring all the backup before starting exist with 
bin/backup.sh -u admin  -P BACKUPPASSWORD -r /media/add/exist/full20190509-0500.zip -ouri=xmldb:exist:///db
I then 
- updated my wrapper.conf (updated some environment variable and wrapper.app.user)
- updated my conf.xml (adding cron job and sparql module), 
- installDaemon.sh
- startDaemon.sh 
- service eXist-db start

I then run a script with repair as instructed by the backup and all my packages where repaired, except for the SPARQL module. because the repair had sent my computer in swap I then stopped exist and rebooted.

on reboot exist would not start any longer, with exist.log and wrapper.log complaining that the dashboard package could not be found. I assume here my mistake was to restore the old dashboard in the new exist. fair enough.

I then did the same as above again skipping the restore before starting eXist and once I had eXist 4.6.1 running I restored the applications and libraries one by one with the normal restore command (pointing to the unzipped backup and without -ouri) with eXist running. I first restored users, then config, then data libraries and finally the applications, omitting the core applications. I then run the repair which hit the java heap space for the SPARQL module. I reinstalled the module from package manager as well as other modules I use which are not my applications. I then registered all RESTxq with exrest:register-module and reindexed the rdf. 

And finally everything seems to be working again!



# RECOVERY
(from [https://github.com/eXist-db/exist/blob/develop/RECOVERY.md](https://github.com/eXist-db/exist/blob/develop/RECOVERY.md))
For full documentation on backup, restore, consistency checks, and emergency
export procedures, see <https://exist-db.org/exist/apps/doc/backup>.

## Create (emergency) backup

With the "Emergency Export tool" (see <https://exist-db.org/exist/apps/doc/backup#emergency-export-tool>)
it is possible to create a 'regular' backup of the database, but it can also handle many situations with
a database corruption. During the export process the database should not be running.

```sh
./bin/export.sh --direct --check-docs
```

By default a ZIP file is written into the 'export' directory. Please check `./bin/export.sh --help`
for available command-line options.

## Recovering from a corrupted index

To recover from a corrupted index, perform the following steps:

1. Stop the running eXist database instance
2. Change into directory `$EXIST_HOME/data` or another directory you specified
   as data directory in the configuration (`$EXIST_HOME/etc/conf.xml`).
3. Delete
   the following resources:
   - All ".dbx" files EXCEPT blob.dbx, collections.dbx, dom.dbx, and symbols.dbx
   - All ".lck" lock files
   - All ".log" transaction log files
   - The "lucene" and "range" directories
4. Trigger a reindex in order to reconstruct the secondary indexes, via the
   eXist-db XQuery function `xmldb:reindex("/db")`. This can be executed directly
   via the Java admin client, or, alternatively, on the command line via the
   following command:

    ```sh
    ./bin/client.sh --xpath "xmldb:reindex('/db')" --optionuri=xmldb:exist:///
    ```

Please check `./bin/client.sh --help` for available command-line options,
e.g., for supplying a username and password.

WARNING

Please make sure that the file and directory ownership of the data directory regarding user existdb and group existdb is set properly. For example, executing the commands above as user root will spoil the user and group ownership of files and directories.

A suggested option is to chnage user and group ownership of files and directories in data by issuing the following command in the data directory
`chown -R existdb:existdb *`


## Deleting all data in the database

> **! WARNING: This really will delete the data in the database !**

To completely wipe a database—for example, in order to restore a backup onto
a clean database—perform the following steps:

1. Stop the running eXist database instance
2. Delete all files and directories from the "data" directory

> Note that restoring from a backup (or parts of it) does not automatically
> delete all data in the database, nor does it necessarily require manually
> wiping the existing data using this procedure. If a restore is performed
> on a database with data, the restore process will upload the collections
> and documents contained in the backup. Collections and documents which exist
> in the database but are not part of the backup will not be modified.

## Restoring from a backup

To restore the database files from a backup, you can use either the Java Admin
Client or the backup command line utility. A backup file (or directory) can be
efficiently restored via the command-line:

```sh
./bin/backup.sh --restore full20210925-1600.zip --dba-password \
    <backup-password> --rebuild --optionuri=xmldb:exist:///
```

Note that for this command the database should not run as a server.

Please check `./bin/backup.sh --help` for available command-line options.


Rebase git in old branches git pull --rebase origin master
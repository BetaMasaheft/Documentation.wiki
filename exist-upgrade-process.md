notes on upgrade process
* upgrade to required JAVA version (needs more notes...)
* ...
* backup apps and collection.conf
* stop exist if running
* terminal navigate to exist `sudo rm -r exist`
* clone a new exist master from http 
````
  $ git clone https://github.com/eXist-db/exist.git
  $ cd exist
  $ git checkout master
````
* build adding the prepended variable JAVA_HOME 
* echo the variable `echo JAVA_HOME`

````
$ sudo JAVA_HOME="/usr/lib/jvm/java-8-openjdk-amd64/jre" ./build.sh
````
* install deamon to run as a service

````
$ sudo tools/yajsw/bin/installDaemon.sh
````
* answer n when prompted
* set conf.xml to use 1024M cache and nodesbuffer -1 
* start exist with deamon to run as a service

````
$ sudo tools/yajsw/bin/startDaemon.sh
````
* import packages
    * xqjson
    * [expath](http://exist-db.org/exist/apps/public-repo/packages/expath-crypto-exist-lib.html?eXist-db-min-version=2.3.0)
* create new admin account (if not Pietro, you will need to change password where used)
* import apps
* import collection.conf files
* index
* open, minor modify and save rest Xquery files to updated register
* set view.xql prermissions to disallow access
* create all accounts again
* disable guest account
* fix problems....
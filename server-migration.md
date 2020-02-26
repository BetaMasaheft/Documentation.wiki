The following are most of the steps taken for the migration to a new server done in 2020, collected here for future reference.

I was given a new virtual server with Ubuntu 18.04, but nothing else on it.

# backup !

# Added new user 

`Sudo adduser Pietro`
added new user to sudoers Instructions [here](https://www.digitalocean.com/community/tutorials/how-to-add-and-delete-users-on-ubuntu-18-04)

# initialization of disk

## initialization
Used instructions to [initialize disk](https://www.ugg.li/linux-neue-festplatte-hinzufugen-formatieren-und-mounten/)

## mounting
* Mounted formatted disk /dev/sdb1 to /media/add
* To set automount of sdb1 on media/add at boot [following these instructions](https://confluence.jaytaala.com/display/TKB/Mount+drive+in+linux+and+set+auto-mount+at+boot )

# configuration of firewall

# installing nginx

# installing Java JDK

# installing Apache Jena and Apache Jena Fuseki

## install Tomcat

## install Apache Jena

## install Apache Jena Fuseki
### restore data from backup in triplestore

# install IIPImage Server

# install eXist-db
## restore data from backup in eXist-db

# registered security key for HTTPS traffic

# install Collatex


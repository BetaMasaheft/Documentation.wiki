## webserver proxy
Beta Masaheft works behind a webserver. on the server this is Nginx, but locally, you might want another server. Mac OS for example is shipped with apache httpd.
for both cases you find here basic instructions

https://exist-db.org/exist/apps/doc/production_web_proxying.xml

to properly see the bm app locally you need to have reverse proxying, otherways most links will fail, as they go back to root and you want instead to stay at the app level.

this is my configuration on Mac OS 10.12

here is a good starting point https://medium.com/@JohnFoderaro/how-to-set-up-apache-in-macos-sierra-10-12-bca5a5dfffba
but I have this setting

````
<VirtualHost *:80>
    ProxyRequests       off
    ServerName      bet.mas
    ProxyPass       /   http://127.0.0.1:8080/exist/apps/BetMas/
    ProxyPassReverse    /   http://127.0.0.1:8080/exist/apps/BetMas/
    ProxyPassReverseCookieDomain localhost bet.mas
    ProxyPassReverseCookiePath /exist /
    RewriteEngine       on
    RewriteRule         ^/(.*)$     /$1   [PT]
</VirtualHost>
````
in /etc/apache2/extra/httpd-vhosts.conf

checking with `apachectl -S` will hint at what modules you are missing.
I had to uncomment in /etc/apache2/httpd.conf 
- mod_proxy
- mod_proxy_http
- mod_rewrite
- mod_authz_host.so
- mod_authz_core.so
- mod_userdir.so
- mod_vhost_alias.so
 and below in the same configuration, also uncomment the following lines
- Include /private/etc/apache2/extra/httpd-userdir.conf
- Include /private/etc/apache2/extra/httpd-vhosts.conf

one thing which is in the tutorial but not on the exist documentation page is that you need to register also in /etc/hosts your new local domain. I have added there

````
#exist local proxyed
127.0.0.1       bet.mas
````

## environment variables

before starting exist-db you will have to set some environment variables on the system, which will be used to run the app, especially ExistAdmin and ExistAdminPw

assuming you have set, as you should have, your admin account in exist-db,

in your Terminal run
```
$ export ExistAdmin=YOURADMINNAME
$ launchctl setenv ExistAdmin $ExistAdmin
$ export ExistAdminPw=YOURADMINPassword
$ launchctl setenv ExistAdminPw $ExistAdminPw
```
restart exist and running available-environment-variables you will see the names of the variables which are now available to exist-db
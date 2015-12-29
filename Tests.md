`mvn clean test`only runs a subset of the available tests.
Some of the test need special setup. To run them, adjust `test.properties` and run `mvn test -Dfull`

Ssh Setup
=========

Make sure to can ssh to the host specified in test.properties, authenticating with your public key, not a password. If the key is protected with a passphrase, store this passphrase in ~/.ssh/passphrase to make if available to SshNodes. 

Webdav Setup 
============

Ubuntu 10.10 or later
---------------------

(see also: http://how-to.linuxcareer.com/webdav-server-setup-on-ubuntu-linux)

* `sudo apt-get install apache2`
* `sudo a2enmod dav`
* `sudo a2enmod dav_fs`
* `sudo mkdir /var/www/webdav`
* `sudo chown www-data:www-data /var/www/webdav`
* `sudoedit /etc/apache2/mods-available/dav_fs.conf`
>     DAVLockDB ${APACHE_LOCK_DIR}/DAVLock
>     <Directory "/var/www/webdav">
>       Dav On
>       Options +Indexes
>     </Directory>
>     Alias /webdav /var/www/webdav

* ensure the lock file exists:
  * `sudo touch /var/lock/apache2/DAVLock`
  * `sudo chown www-data:www-data /var/lock/apache2/DAVLock`
* `sudo /etc/init.d/apache2 reload`
* point your browser to `http://localhost/webdav` to verify. You should get an empty directory listing

Mac OS
------

(tested with El Capitan)

* sudo apachectl start
* /etc/apache2/httpd.conf: make sure the following lines are present
    * LoadModule dav_module
    * LoadModule dav_fs_module
    * LoadModule dav_lock_module
    * Include /private/etc/apache2/extra/httpd-dav.conf

* In /private/etc/apache2/extra/httpd-dav.conf add
>     Alias /webdav "/Library/WebServer/WebDAV"
>     <Directory "/Library/WebServer/WebDAV">
>        Dav On
>        Options +Indexes
>        Require all granted   
>     </Directory>
and change the lock file to 
> DavLockDB "/var/webdav/DavLock"

* `sudo mkdir -p /var/webdav` for lock file
* `sudo chown -R _www:_www /var/webdav` 
* `sudo mkdir -p /Library/WebServer/WebDAV` for data
* `sudo chown -R _www:_www /Library/WebServer/WebDAV`
* `sudo apachectl graceful`
* point your browser to `http://localhost/webdav`. 
* trouble shooting
  * try "apachectl -S" to check the apache config
  * open http://localhost:80 to check if apache starts
  * if you get 'permission denied', you forgot Options +Indexes
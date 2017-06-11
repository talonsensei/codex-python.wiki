First download the XabTracker 3.5 GitHub zipfile and unpack in `/usr/local/var/`  

Follow the deployment instructions. This document will record deviations or additions to that document.   

Move to `/usr/local/var/xabtracker_3.5` and activate the virtual environment `workon devspace`   

* Update Homebrew
* Changed django version to 1.9.11 in minimum_pip_requirements.txt
* **Must change httpd version** to 2.4+ for MacOS Sierra - using 2.4.25
* Use new flags for installing mod_wsgi: `brew install mod_wsgi --with-homebrew-httpd24`
* Changed edit `/usr/local/etc/apache2/2.4/httpd.conf` to include `LoadModule wsgi_module /usr/local/opt/mod_wsgi/libexec/mod_wsgi.so`
* Changed postgres version to 9.6.3: `sudo su postgres -c '/usr/local/Cellar/postgresql/9.5.0/bin/initdb -D /usr/local/var/postgres/data'`
* Postgres syntax changed: `postgres=# CREATE ROLE bfxadmin CREATEDB LOGIN PASSWORD 'bfx_admin' CREATEROLE;
CREATE ROLE`
* Skipping setting up daemons because I don't want this always running on my laptop
* Edited the httpd-vhosts.conf file to reflect this install and fix a few apparent (?) errors

```
<VirtualHost *:80>
    WSGIDaemonProcess / processes=2 threads=15
    WSGIApplicationGroup %{GLOBAL}
    WSGIScriptAlias / /usr/local/var/xabtracker_3.5/ri/wsgi.py
    
    ServerAdmin evans.markc@gmail.com
    DocumentRoot "/usr/local/var/xabtracker_3.5"
    ServerName localhost
    ErrorLog "/usr/local/var/apache2/log/bali-error_log"
    CustomLog "/usr/local/var/apache2/log/bali-access_log" common

    <Directory "/usr/local/var/xabtracker_3.5/ri">
    <Files wsgi.py>
        Require all granted
        Options FollowSymLinks
        Order deny,allow
        Allow from all
    </Files>
    </Directory>

    <Directory "/usr/local/var/xabtracker_3.5">
       Require all granted
       Options FollowSymLinks
       Order allow,deny
       Allow from all
    </Directory>

    # This line may need to be 'admin' instead of 'smart_admin'
    Alias "/static/admin" "/usr/local/var/xabtracker_3.5/static/smart_admin"
 
    # This line may need to be 'admin' instead of 'smart_admin'
    <Directory "/usr/local/var/xabtracker_3.5/static/smart_admin">
       Require all granted
       Options FollowSymLinks
       Order allow,deny
       Allow from all
    </Directory>

    Alias "/static" "/usr/local/var/xabtracker_3.5"
    <Directory "/usr/local/var/xabtracker_3.5/static">
       Require all granted
       Options FollowSymLinks
       Order allow,deny
       Allow from all
    </Directory>

    Alias "/media" "/usr/local/var/xabtracker_3.5/media"
    <Directory "/usr/local/var/xabtracker_3.5/media">
       Require all granted
       Options FollowSymLinks
       Order allow,deny
       Allow from all
    </Directory>

</VirtualHost>
```  
* Ignored instructions about the circular nature of the Postgres db and how to dump it from Maui. A core_schema.sql already exists in support_files so just jump straight to the pg_restore step
```pg_restore -U bfxadmin --dbname=bfxdb /usr/local/var/xabtracker_3.5/support_files/core_schema.sql```

* Edit wsgi.py file
```
dev_path = '/Users/evans/.virtualenvs/devspace/'
sys.path.insert(0,'/usr/local/var/xabtracker_3.5')
sys.path.insert(0,'/usr/local/var/xabtracker_3.5/ri')
```
* Edit settings.py
```
BASE_PATH='/usr/local/var/xabtracker_3.5'
ALLOWED_HOSTS = ['*'] # ex: xoma.com 
ADMINS = (('Mark Evans', 'evans@evans.markc@gmail.com'),)
```


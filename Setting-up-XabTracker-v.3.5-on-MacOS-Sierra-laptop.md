First download the XabTracker 3.5 GitHub zipfile and unpack in `/usr/local/var/`  

Follow the deployment instructions. This document will record deviations or additions to that document.   

Move to `/usr/local/var/xabtracker_3.5` and activate the virtual environment `workon devspace`   

* Update Homebrew
* Changed django version to 1.9.11 in minimum_pip_requirements.txt
 - This was problematic to troubleshoot, so downgraded install to django 1.9.2, which is what Tizona uses
 - Also upgraded django-debug-toolbar to current version == 1.8
* **Must change httpd version** to 2.4+ for MacOS Sierra - using 2.4.25
* Use new flags for installing mod_wsgi: `brew install mod_wsgi --with-homebrew-httpd24`
* Changed edit `/usr/local/etc/apache2/2.4/httpd.conf` to include `LoadModule wsgi_module /usr/local/opt/mod_wsgi/libexec/mod_wsgi.so`
* Changed postgres version to 9.6.3: `sudo su postgres -c '/usr/local/Cellar/postgresql/9.6.3/bin/initdb -D /usr/local/var/postgres/data'`
* Postgres syntax changed in 9.6.3: `postgres=# CREATE ROLE bfxadmin CREATEDB LOGIN PASSWORD 'bfx_admin' CREATEROLE;
CREATE ROLE`
   - There were problems loading `core_schema.sql` in that a few tables were missing. Tried several versions of file with same effect
   - Downgraded Postgres to 9.5.7
   - `/usr/local/Cellar/postgresql@9.5/9.5.7/bin/pg_ctl -D /usr/local/var/postgresql@9.5/data -l logfile start`
   - Since this is an older version of postgres, homebrew did not symlink the bin into /usr/local/bin, so I had to add the path to .bash_profile
   - Create role syntax remains unchanged in 9.5.7 version from install guide
   - Now, running 9.5.7, load of core_schema.sql was successful without losing tables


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

    Alias "/static/admin" "/usr/local/var/xabtracker_3.5/static/admin"
 
    <Directory "/usr/local/var/xabtracker_3.5/static/admin">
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
* Had problems getting Debug toolbar and the Devserver to work.
  - Added 'debug_toolbar.middleware.DebugToolbarMiddleware', to MIDDLEWARE_CLASSES
  - Problems getting the runserver to serve static files. Since all of the templates include 'static' in the URL, it ends up being appended twice in the runserver, so it can't find anything. But it works fine with the Apache production server. 
    - So ran `collectstatic`, which put all the static files in `xabtracker_3.5/static`
    - created a copy of `xabtracker_3.5/static` at `xabtracker_3.5/httpd_static` and added `STATICFILES_DIRS = (BASE_PATH + '/httpd_static/',)` to `settings.py`
    - created copy of `static` at `xabtracker_3.5/ri/static/static/`. With this, the runserver now serves static files properly when DEBUG = True
    - Side effect is when `collectstatic` is run, now in `static` there is a nested copy of `static`. But as we don't anticipate changing templates, it should be okay. Everything runs clean, runserver and Apache, can even run Apache in DEBUG=True and get the debug toolbar. But will need to be careful changing any static files to make sure things are copied properly to all the necessary places.


* Had to modify fabric script fab_file.py so that I could run it and generate documentation.
* Had to add initial plate layouts to database
* Make sure to add the first antigen as Ag0 as N/A. This is used for sequencing assays.
* Had to modify `ri/assays/data_parsers.py` methods straight_elisa_parse_file and softmax_parse_file to accommodate recent changes in the SoftMax file format, where they do not include a 'Temperature (C)' before the column numbers.
   * So added    
     ```   
         col_headers1 = '123456789101112' # represents the column headers only   
         # Then inside of the 'if values_match:' block add this   
         if values_match.group(1).strip().replace("\t",'') == col_headers1: continue   
     ```   


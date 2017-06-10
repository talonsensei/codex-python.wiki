First download the XabTracker 3.5 GitHub zipfile and unpack in `/usr/local/var/`  

Follow the deployment instructions. This document will record deviations or additions to that document.   

Move to `/usr/local/var/xabtracker_3.5` and activate the virtual environment `workon devspace`   

* Update Homebrew
* Changed django version to 1.9.11 in minimum_pip_requirements.txt
* Changed edit `/etc/apache2/httpd.conf` to include `LoadModule wsgi_module /usr/local/Cellar/mod_wsgi/4.5.7/libexec/mod_wsgi.so`
 


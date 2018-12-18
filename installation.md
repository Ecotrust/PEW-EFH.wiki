# Installing PEW EFH

## Dependencies
* git
* vagrant (if installing to vm)

## VM Setup (currently not working - needs vagrant provision updates)
* Check out the code
* Create and update mp/settings_local.py
  * `cp PEW-EFH/mp/settings_local.template PEW-EFH/mp/settings_local.py`
  * MEDIA_ROOT = '/home/vagrant/marine-planner/mediaroot' 
  * MEDIA_URL = '/media/'
  * SOCKET_URL = ''
  * SOCIAL_AUTH_GOOGLE_PLUS_KEY = ''
  * SOCIAL_AUTH_GOOGLE_PLUS_SECRET = ''
  * ADMIN_MEDIA_PATH = '/home/vagrant/.virtualenvs/marine-planner/lib/python2.7/site-packages/django/contrib/admin/static/admin/'
* `vagrant up`
* `vagrant ssh`
* `dj syncdb` [ dj is alias for `python manage.py` ]
* `dj loaddata fixtures/layer_data.json`
* `dj loaddata fixtures/project_settings.json`
* `dj site localhost:8000`
* `dj createsuperuser`
* `djrun` [ same as `python manage.py runserver 0.0.0.0:8000` ]
* Point a browser at http://localhost:8000

## Independent Server Setup
* Update: 
```
sudo apt-get update
sudo apt-get upgrade
```
* install:
  * git
  * python-dev
  * python-pip
  * python-virtualenv
  * postgresql-9.3
  * postgresql-9.3-postgis-2.1
  * postgresql-server-dev-9.3
  * gdal-bin
  * libgdal-dev
```
sudo apt-get install git vim python2.7-dev python-pip python-virtualenv -y
```
* PostgreSQL (10) for Ubuntu 18.04+ (updated)
```
sudo add-apt-repository ppa:ubuntugis/ubuntugis-unstable
sudo apt-get update
sudo apt install postgresql postgresql-contrib sudo apt-get install postgresql-10-postgis-2.5 postgresql-server-dev-10 --force-yes -y
```
* For PostgreSQL 9.6 (older)
```
sudo add-apt-repository "deb https://apt.postgresql.org/pub/repos/apt/ trusty-pgdg main"
sudo apt-get update
sudo apt-get install postgresql-9.6 postgresql-9.6-postgis-2.4 postgresql-server-dev-9.6 --force-yes
```
* for pillow install in setup script:
```
sudo apt-get install libtiff5-dev libjpeg8-dev zlib1g-dev libfreetype6-dev liblcms2-dev libwebp-dev tcl8.6-dev tk8.6-dev python-tk -y
```
* more dependencies
```
sudo apt-get install libcurl4-openssl-dev libssl-dev -y
```
* Check out the code
```
sudo mkdir /usr/local/apps/
cd /usr/local/apps/
git clone https://github.com/Ecotrust/PEW-EFH.git
```
## Provision Via Script
While trying to use these notes from years ago, I struggled to reinstall this tool. Halfway through doing everything by hand (see below) I found a provisioning script to do a lot of the work for me:
```
cd /usr/local/apps/PEW-EFH/scripts
sudo su root
./provision.sh
```

## Provision By Hand
This doesn't fully work, and has many extraneous steps.
* create python virtual environment folder:
```
cd /usr/local/apps/PEW-EFH
virtualenv pew-env
source pew-env/bin/activate
```
* Install GEOS:
```
wget http://download.osgeo.org/geos/geos-3.3.0.tar.bz2
tar xjf geos-3.3.0.tar.bz2
cd geos-3.3.0
./configure
make
sudo make install
```
* install GDAL:
```
cd /tmp
wget https://download.osgeo.org/gdal/1.10.1/gdal-1.10.1.tar.gz
tar xzf gdal-1.10.1.tar.gz
cd gdal-1.10.1/
./configure
make
sudo make install
```
## Resume regularly scheduled installation
* madrona currently requires elementtree to be installed separately:
```
cd /tmp
wget http://effbot.org/media/downloads/elementtree-1.2.6-20050316.tar.gz
tar -xvzf elementtree-1.2.6-20050316.tar.gz
cd /tmp/elementtree-1.2.6-20050316
python setup.py install
```

* Create and update mp/settings_local.py
  * SECRET_KEY = [something new]
  * ###IF ON PRODUCTION SERVER
    * DATABASES 
      * 'NAME': 'efh'
      * 'USER': 'efhdbuser'           <- create in following step
      * 'HOST': 'localhost'
      * 'PASSWORD': 'efhdbpassword' <- create in following step
  * ###IF ON VAGRANT
    * DATABASES 
      * 'NAME': 'efh'
      * 'USER': 'postgres'
      * #'HOST': 'localhost'
      * #'PASSWORD': ''
  * MEDIA_ROOT = '/usr/local/apps/PEW-EFH/mediaroot' 
  * MEDIA_URL = '/media/'
  * SOCKET_URL = ''
  * SOCIAL_AUTH_GOOGLE_PLUS_KEY = ''
  * SOCIAL_AUTH_GOOGLE_PLUS_SECRET = ''
  * ADMIN_MEDIA_PATH = '/usr/local/apps/PEW-EFH/pew-env/lib/python2.7/site-packages/django/contrib/admin/static/admin/'
* edit scripts/provision.sh
  * PROJECT_NAME="PEW-EFH"
  * ###IF ON PRODUCTION SERVER
    * USER="postgres"
  * ###IF ON VAGRANT
    * USER="vagrant"
  * PROJECT_DIR=/usr/local/apps/PEW-EFH/mp
  * VIRTUALENV_DIR=/usr/local/apps/PEW-EFH/pew-env
  * APP_DB_NAME="efh"
  * check `CREATE DATABASE` and `\connect` values (should be `$APP_DB_NAME`)
  * ###IF ON PRODUCTION SERVER
    * all 'su - vagrant' instances are replaced with 'bash'

###IF ON PRODUCTION SERVER
`sudo su postgres`

`createuser -P efhdbuser` <- from settings above, same with pw

`exit`

###IF ON VAGRANT
* Run provision by hand. 
* Run the psql lines as posgres without variables
* `mkdir /home/vagrant/.pip_download_cache`

Add db user to pg_hba.conf ("10" for postgres 10, "9.6" otherwise):
* `vim /etc/postgresql/10/main/pg_hba.conf`
* add lines:
  * `host    username   dbname    127.0.0.1/32  trust`   
  * `host    username   dbname    ::1/128       trust`
* ##IF VAGRANT HAVE FIRST ENTRY:
  * `local   all        all                     peer`
* save and close
* restart postgres: `sudo service postgresql restart`

`/usr/local/apps/PEW-efh/scripts/provision.sh`  <- whatever you named your provisioning script

`sudo chown -R {username} /usr/local/apps/PEW-EFH/mp/logs/`

## Configuring the Database

Hack to support old GeoDjango on new servers (thanks to [nachopro](https://stackoverflow.com/a/18721622)):
`vim /usr/local/apps/PEW-EFH/pew-env/lib/python2.7/site-packages/django/contrib/gis/geos/libgeos.py`
* Find the line `ver = geos_version().decode()`
* Edit it to read `ver = geos_version().decode().split(' ')[0]`

`dj syncdb`

`dj migrate`

## Loading Data Into Database
If you have a DB dump of an existing server, you can skip these next two bits and just run:
```
psql -U postgres -d efh -f /path/to/your/db_dump.sql
```

### Base data and Scenario Cell Planning Units (for filtering, scenario.models.GridCell)

`dj loaddata /usr/local/apps/PEW-EFH/mp/fixtures/layer-data.json`

`dj loaddata /usr/local/apps/PEW-EFH/mp/fixtures/project-settings.json`

(this next one will take a while):

`dj loaddata /usr/local/apps/PEW-EFH/mp/fixtures/scenario_species.json`

### Detailed Aggregate Planning Unit Layer Import (drawing.models.GridCell)

Get the SQL file created in the first steps of [this process](https://github.com/point97/marine-planner/blob/ofr/docs/Updating_for_new_grid.md#create-a-sql-file-and-load-new-gridcell-data) and put it somewhere handy.

Following along, use these variations on those steps to load the data:

`psql -U postgres -d efh -f /usr/local/apps/PEW-EFH/data/PU_EFH_Metrics.sql` <-replace file and path with your own

`dj install_media`

use `djrun` to test that things are working as expected

## Tilestache
In an effort to support as many found layers as possible, early efforts to run a WMS locally were made before MapBox Studio offered flexible and affordable (free) plans. The process was arduous, including updating/reprojecting the shapefile, cobbling together several tools (old MapBox  tools like TileMill and TileStream) to generate XML style files, and then mofifying those files by hand to run on Tilestache wherever we put them on the server.

While this process should not be continued, many legacy layers (43) exist on the production server. Moving them to MapBox would take time and require restyling all of them inside of MapBox Studio, and would risk being enough data that MapBox would no longer be a free option.

Documentation on the installation process for Pew EFH servers can be found here: https://github.com/Ecotrust/PEW-EFH/wiki/Serving-UTF-Grid-Tiles 

Documentation for the TileStache project can be found here: http://tilestache.org/ 

## Installing on NGINX/uWSGI 
For reference [go here](http://uwsgi-docs.readthedocs.org/en/latest/tutorials/Django_and_nginx.html)

From inside your virualenv:
* `sudo apt-get install libpcre3 libpcre3-dev`
* `apt-get install uwsgi uwsgi-plugin-python`
* `pip install uwsgi`
* test uwsgi install with `uwsgi --http :8000 --wsgi-file /usr/local/apps/PEW-EFH/mp/wsgi.py`
* `sudo apt-get install nginx`
* `sudo cp /usr/local/apps/PEW-EFH/deploy/efh.conf /etc/nginx/sites-available/efh`
* `sudo rm /etc/nginx/sites-enabled/default`
* `sudo ln -s /etc/nginx/sites-available/efh /etc/nginx/sites-enabled/efh`
* `sudo service nginx (re)start`
* copy relevant content from deploy/rc.local.template to /etc/rc.local to run uwsgi ini (deploy/efh_uwsgi.ini) on boot
* `sudo chmod 777 /usr/local/apps/PEW-EFH/mp/logs/main.log` <- TODO: make this not necessary
* `sudo reboot 0`
* In a few minutes, test your URL in a browser to see that everything came up as expected
* Note: This will not work on Vagrant if you are using shared folders to load your tool - rc.local runs before those finish syncing. To test what will happen in deployment, feel free to run /etc/rc.local as root.

### Automatic (Unattended) Security Updates
From the document [Using the "unattended-upgrades" package](https://help.ubuntu.com/community/AutomaticSecurityUpdates#Using_the_.22unattended-upgrades.22_package)

Install the unattended-upgrades package if it isn't already installed (sudo apt-get install unattended-upgrades). 

To enable it, do:
```
sudo dpkg-reconfigure --priority=low unattended-upgrades
```
(it's an interactive dialog) which will create `/etc/apt/apt.conf.d/20auto-upgrades` with the following contents:
```
APT::Periodic::Update-Package-Lists "1";
APT::Periodic::Unattended-Upgrade "1";
```
To have the server automatically reboot when necessary to install security upddates:
1. install the package `update-notifier-common`
```
sudo apt-get install update-notifier-common
```
1. edit the file `/etc/apt/apt.conf.d/50unattended-upgrades` near the bottom you will find the line
```
//Unattended-Upgrade::Automatic-Reboot "false";
```
uncomment it and set value to true:
```
Unattended-Upgrade::Automatic-Reboot "true";
```
To tell the server what time is most safe to reboot (when needed), uncomment the line
```
//Unattended-Upgrade::Automatic-Reboot-Time "02:00";
```
And set the time to your desired restart time.

Read the source document for more details.


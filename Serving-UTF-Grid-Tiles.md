# UTF-Grid Tiles with Mapnik and TileStache

## Installation
Normally we would use our tile server for this, but it does not seem to be up-to-date enough to support UTF-Grid tiles. Currently reinstalling everything on it seems a bit risky, so we'll install locally on our server.

Run the following:
```
sudo apt-get install -y git python2.7-dev libboost-all-dev redis-server uwsgi-plugin-python uwsgi python-virtualenv tilestache
```
Run the following for EFH:
```
cd /usr/local/apps/
git clone https://github.com/Ecotrust/efh-tilestache.git
cd efh-tilestache
virtualenv env
source /usr/local/apps/tilestache/env/bin/activate
pip install -r requirements.txt
```
Then you can skip down to 'Create TileStache uWSGI Definition'

IF NOT EFH:
```
cd /usr/local/apps/
mkdir tilestache
cd tilestache
virtualenv env
source env/bin/activate
```
and...
Use pip to install:
* redis==2.10.3
* ModestMaps==1.4.6
* TileStache==1.50.1
* mapnik==0.1
* Pillow==2.9.0

## Configuring the tools and data
Be sure you have the following files saved somewhere on the tile server:
* the shapefile
* a Mapnik XML style file

Be sure that the .xml file points at the current location of the shapefile.

Now you will write a config file for tilestache.
`vim tilestache.cfg`
```
{
  "cache": {
    "name": "Redis",
    "host": "localhost",
    "port": 6379,
    "db": 0
  },
  "layers": {
    "PEW_coral_sponge_pred_hab_suit_all_utfgrid": {  ### The name of your layer ###
      "provider": {
        "class": "TileStache.Goodies.Providers.MapnikGrid:Provider",
        "kwargs": {
          "fields": [
            "GRIDCODE", ### the attributes you want to expose ###
            "Area_m2"
          ],
          "scale": 4,
          "layer_index": 0,
          "mapfile": "/usr/local/apps/tilestache/xml/PEW_coral_sponge_pred_hab_suit_all_utfgrid.xml"
                    ### The location of your mapnik xml style file ###
        }
      }
    }
  }
}
```

## Serve with uWSGI and NGINX
`vim tilestache_wsgi.py`
```
import sys, site, os

project = '/usr/local/apps/tilestache'
ve = '/usr/local/apps/tilestache/env'
vepath = os.path.join(ve, 'lib/python2.7/site-packages')
config_file = os.path.join(project, 'tilestache.cfg')

prev_sys_path = list(sys.path)
# add the site-packages of our virtualenv as a site dir
site.addsitedir(vepath)
# add the app's directory to the PYTHONPATH
sys.path.append(project)
sys.path.append(os.path.dirname(os.path.abspath(__file__)))

# reorder sys.path so new directories from the addsitedir show up first
new_sys_path = [p for p in sys.path if p not in prev_sys_path]
for item in new_sys_path:
    sys.path.remove(item)
sys.path[:0] = new_sys_path

import TileStache
application = TileStache.WSGITileServer(config_file)
```
## Create TileStache uWSGI Definition
If you are installing from the efh repo, you will need to change references below from `/usr/local/apps/tilestache` to `/usr/local/apps/efh-tilestache`. Alternatively you could instead `mv` 'efh-tilestache' to just 'tilestache'

`vim /etc/uwsgi/apps-available/tilestache.ini`
```
[uwsgi]
workers = 1
chdir = /usr/local/apps/tilestache
mount = /=/usr/local/apps/tilestache/tilestache_wsgi.py
virtualenv = /usr/local/apps/tilestache/env
host = true
uid = www-data
gid = www-data
plugins = python27   ### or 34 or whatever python you're using ###
```
`sudo ln -s /etc/uwsgi/apps-available/tilestache.ini /etc/uwsgi/apps-enabled/tilestache.ini`

`sudo service uwsgi restart`

`sudo vim /etc/nginx/sites-enabled/[conf]` ### whatever your conf file is ###
```
[inside your server definition]...
    location /tiles/ {
        rewrite ^/tiles/(.*)  /$1 break;
        uwsgi_pass unix:///var/run/uwsgi/app/tilestache/socket;
        include uwsgi_params;
        add_header Access-Control-Allow-Origin *;
        add_header 'Access-Control-Allow-Headers' 'X-Requested-With';
    }
...
```
`sudo service nginx restart`

## Displaying exposed attributes on click
To get popups to show on clicking on the map, you must have done the following things:
* serve the layer as utf grid tiles (see above)
* Point the layer's 'utfurl' field at it: http://jachimo.ecotrust.org/tiles/PEW_coral_sponge_pred_hab_suit_all_utfgrid/${z}/${x}/${y}.json
* have the necessary fields exposed in your tilestache config file (see "Configuring the tools and data" above )
* include the display logic in media/js/clickAttributes.js under getGridAttributes()

Examples:
```
        if ('UniqueID' in data) {
            attrs.push({'display': 'UniqueID (for testing)', 'data': data['UniqueID']});
        }

        if ('COM_allow' in data) {
            var com_allow = ((data['COM_allow'] == 'no') ? 'Prohibited' : 'Allowed') ;
            attrs.push({'display': 'Commercial Fishing', 'data': com_allow});
        }
```

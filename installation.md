# Installing PEW EFH

## Dependencies
* git
* vagrant (if installing to vm)

## VM Setup
* Check out the code
* Create and update mp/settings_local.py
  * MEDIA_ROOT = '/home/vagrant/marine-planner/media' 
  * MEDIA_URL = '/media/'
  * SOCKET_URL = ''
  * SOCIAL_AUTH_GOOGLE_PLUS_KEY = ''
  * SOCIAL_AUTH_GOOGLE_PLUS_SECRET = ''
  * ADMIN_MEDIA_PATH = '/home/vagrant/.virtualenvs/marine-planner/lib/python2.7/site-packages/django/contrib/admin/static/admin/'
* `vagrant up`
  * (ignore) Exceptions: Exception: Your MEDIA_ROOT setting has to be a directory other than your madrona or project media folder!
* `vagrant ssh`
* `dj loaddata data_manager/fixtures/ofr_data_manager.json` [ dj is alias for `python manage.py` ]
* `dj loaddata mp-settings/fixtures/ofr_mp_settings.json`
* `dj site localhost:8000`
* `dj createsuperuser`
* `djrun` [ same as `python manage.py runserver 0.0.0.0:8000` ]
* Point a browser at http://localhost:8000

## Independent Server Setup
* install:
  * git
  * pip
  * ...
* Check out the code
* Create and update mp/settings_local.py
  * MEDIA_ROOT = '/home/vagrant/marine-planner/media' 
  * MEDIA_URL = '/media/'
  * SOCKET_URL = ''
  * SOCIAL_AUTH_GOOGLE_PLUS_KEY = ''
  * SOCIAL_AUTH_GOOGLE_PLUS_SECRET = ''
  * ADMIN_MEDIA_PATH = '/usr/lib/python2.7/site-packages/django/contrib/admin/static/admin/'

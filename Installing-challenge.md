**Work in progress**

* Use postgresql databases (`apt install postgresql libpq-dev`)
* Have python3 and python3-pip installed (`apt install python3-pip`)
* git clone
* cd to project directory
* create virtual environment (`python3 -m venv env`)
* activate virtual environment (`source env/bin/activate`)
* install dependencies (`make prod`)
* set up database (create user and db)
* set up project settings (`cp challenge/settings/prod_example.py challenge/settings/prod.py` and `sensible-editor challenge/settings/prod.py`)
* set up SQL, migrate (`DJANGO_SETTINGS_MODULE='challenge.settings.prod' make migrate`)
* gather static files (`make collect_static`)
* set up webserver
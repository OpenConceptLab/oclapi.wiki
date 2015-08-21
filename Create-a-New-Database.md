Sometimes you need to completely create a new database for an installation. This means creating a new mongodb as well as the django web db in postgres:

The fabric file has a clear_databases command that will do 99% of the work. It will:
  1. delete the existing databases
  2. (re)create both the mongo database and the postgres database
  3. generate new auth tokens
  4. set those tokens in the supervisord config files because the web app needs them
  5. signup a special user ("sysadmin" by running ```manage.py create_sysadmin```)

```
fab staging clear_databases
```


2. Then you should load some data via import
  1. There is a standard set of orgs and sources, stored in two CSV files ```ocl_web/fixtures```, see [[Importing orgs and sources]]
  2. Import some concepts and mappings -- see [[Bulk Importing]]
  3. Finally you probably want to retire concepts from import data source: [[Retire Concept Command]]



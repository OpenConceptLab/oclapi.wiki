Sometimes you need to completely create a new database for an installation. This means creating a new mongodb as well as the django web db in postgres:

1. The fabric file has a create_databases command that will do 99% of the work. It will:
  1. delete the existing databases
  2. (re)create both the mongo database and the postgres database
  3. generate new auth tokens
  4. set those tokens in the supervisord config files because the web app needs them
2. However you need to configure the first sys admin user by:
  1. signup a special user, e.g. "sysadmin"
  2. log into the server, and user django management shell command to change the sysadmin user
     by setting user.is_superuser = user.is_staff = True
  3. (I know -- we should automate this...)
3. Then you should load some data via import
  1. tbw
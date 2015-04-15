There is a tool in the web repo that allows easy import/creation of organizations and sources:

```
# remember to set environment variables before running any django commands
# This shell script will set them:
source ~/shell_prep.sh

manage.py create_org --username=sysadmin --csv=fixtures/orgs.csv

manage.py create_source --username=sysadmin --csv=fixtures/ocl_sources.csv
```
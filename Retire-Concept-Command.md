# Retiring Concepts

Given a list of concepts ID's to be retired in the file retire.txt:

```
# in the ocl_web environment

./manage.py retire_concepts --username=sysadmin --org_id=CIEL --source_id=CIEL ~/retire.txt
```
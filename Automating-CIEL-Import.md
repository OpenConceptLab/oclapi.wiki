## Current Process
1. Download zipped OpenMRS v1.11.x concept dictionary from Dropbox (e.g. `openmrs_concepts_1.11.4_20180601.sql.zip`)
2. Unzip and import into MySQL
    * In terminal: `unzip openmrs_concepts_1.11.4_20180601.sql.zip`
    * In mysql shell: `create database ciel_20180601`
    * In terminal: `mysql -u username -p ciel_20180601 < openmrs_concepts_1.11.4_20180601.sql`
    * Note that you can ignore the "global property" if it displays: `ERROR 1146 (42S02) at line 1872: Table 'ciel_20180601.global_property' doesn't exist`
3. Verify that required map sources exist on the target OCL server:
    * In the `ocl_omrs` repo, run this command: `python manage.py extract_db --check_sources --env=... --token=...` where is `qa`, `staging`, or `production` and `token` is the API token of a user that has at least read-only access to the necessary organizations and sources
    * If any organizations or sources are missing, then these currently need to be generated manually and also manually add the new orgs/sources to `__init__.py`
4. Generate the OCL-formatted import files, one for concepts and one for mappings
    * In the `ocl_omrs` repo, run the commands to extract the concepts andd mappings in raw OCL-formatted JSON:
```
python manage.py extract_db --org_id=CIEL --source_id=CIEL --raw -v0 --concepts > concepts.json
python manage.py extract_db --org_id=CIEL --source_id=CIEL --raw -v0 --mappings > mappings.json
```
5. On the OCL server, first import the concepts and then the mappings
    * ...Rafal will need to fill this part in...


## Desired Process
1. Post zipped OpenMRS v1.11.x concept dictionary to OCL API endpoint
    * 
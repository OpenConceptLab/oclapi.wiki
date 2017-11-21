DRAFT

Process:
0. Set up `ocl_omrs` repository
1. Get CIEL SQL file
    * This is made available by Andy Kanter in a Dropbox folder
2. Import CIEL into MySQL
    * Example:
```
create database ciel_20171120
mysql -u uid -p ciel_20171120 < ciel_20171120.sql
```
3. Update `settings.py` with the Mysql database name, uid, and password
3. Verify that mapping sources exist in OCL
    * `env` options are "production", "staging", "qa"
    * `token` must be valid user token that has access to the environment
```
python manage.py extract_db --checksources --env=... --token=...
```
5. Resolve missing sources
6. Generate OCL-formatted JSON import files
```
python manage.py extract_db --org_id=CIEL --source_id=CIEL --raw -v0 --concepts > ciel_20171120_concepts.json
python manage.py extract_db --org_id=CIEL --source_id=CIEL --raw -v0 --mappings > ciel_20171120_mappings.json
```
7. Import into OCL
8. Create new CIEL repository version
9. Download export of new CIEl repository version
10. Verify that new export matches the CIEL SQL file
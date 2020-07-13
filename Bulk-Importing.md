## Overview
OCL exposes a method for submitting a bulk import file to the OCL API that is processed asynchronously on the server. A bulk import file may include creates, updates, or deletes for multiple owners and repositories. This approach is significantly more efficient than using individual REST API calls to modify or create one resource at a time. A bulk import file is processed using the credentials provided in the bulk import request.

Note that OCL also provides two Django management commands for running imports directly on the OCL server by a system administrator (see [Bulk Importing](#Import-Scripts)). Use of the Django management commands is deprecated, however, and we do not guarantee support moving forward. The bulk import API method presented here will replace these Django management commands in the future.

### Bulk Import Syntax
A bulk import script is a JSON lines file, where each line is an OCL-formatted JSON resource. The syntax of each resource is the same as described elsewhere in the OCL documentation, with three modifications:
* Each resource must include a `type` attribute specifying a valid resource type, eg `Concept`, `Source`, `Organization`
* Each resource must define an owner and, if applicable, a repository. These are defined using one or more of these attributes: `owner`, `owner_type`, `source`, `collection`
* Each resource may optionally provide processing directives. Currently supported processing directives are:
    * `__action`: There are 4 action types supported:
        * `CREATE_OR_UPDATE` (default) - By default, the bulk importer will attempt to update a resource if it already exists; otherwise it will try to create a new resource.
        * `CREATE` - The bulk importer will attempt to create a new resource regardless of whether it already exists
        * `UPDATE` - The bulk importer will attempt to update a resource regardless of whether it exists
        * `DELETE` - The bulk importer will attempt to delete a resource
        * `SKIP` - The bulk importer will skip the resource (not currently implemented)
    * `__cascade`: For resources of type `Reference`, it is possible to specify whether and how mappings are cascaded:
        * `None` (default) - No cascading will occur. Only the 
        * `sourcemappings` - Mappings stored in the same source whose `from_concept` matches a concept that is being added to a collection will also be added

### Bulk Import Example
The following bulk import script would create an organization, a source, and a concept:
```
{"type": "Organization", "id": "MyOrg", "name": "My Demo Organization"}
{"type": "Source", "id": "MyTestSource", "short_code": "MyTestSource", "name": "My Test Source", "full_name": "My Test Source", "owner": "MyOrg", "owner_type": "Organization", "description": "Using this source just for testing purposes", "source_type": "Dictionary", "public_access": "View", "default_locale": "en", "supported_locales": "en", "custom_validation_schema": "None"}
{"type": "Concept", "retired": false, "datatype": "None", "concept_class": "Disaggregate", "source": "MyTestSource", "extras": null, "descriptions": null, "owner": "MyOrg", "owner_type": "Organization", "external_id": "HSpL3hSBx6F", "id": "HSpL3hSBx6F", "names": [{"locale": "en", "locale_preferred": true, "external_id": null, "name": "50+, Male, Negative", "name_type": "Fully Specified"}]}
```

### Bulk Import Permissions
The bulk importer processes a bulk import script using the credentials provided in the bulk import request (eg. the `Authorization` request header). All actions taken by the bulk importer use these credentials, meaning that the user must have the required permissions for each action. This includes GET requests that the bulk importer submits to determine whether resources already exist in OCL.

## REST Bulk Import
* Post a JSON import file for asynchronous bulk processing
```
POST /manage/bulkimport/
```

* POST Request Parameters:
  * **test_mode** - default=`false`; set to `true` to only run a test import \<NOT CURRENTLY SUPPORTED!\>
  * **update_if_exists** - default=`true`; set to `false` to skip updating resources that already exist

* Get the status or results of a previously submitted bulk import
```
GET /manage/bulkimport/?task=:taskid[&result=:format]
```
* GET Request Parameters:
  * **task** (Required for GET request) - Task ID of a previously submitted bulk import request
  * **result** (Optional) - default="summary"; format of the results to be returned. Options are:
    * **summary** -- one line of plain text (see `OclImportResults.get_detailed_summary()`)

```
Processed 348 of 348 -- 346 NEW (200:39, 201:307); 1 UPDATE (200:1); 1 DELETE (200:1)
```

* **report** -- longer report of plain text (see `OclImportResults.display_report()`)

```
REPORT OF IMPORT RESULTS:
/orgs/DATIM-MOH-BW-FY19/collections/HTS-TST-N-MOH-HllvX50cXC0/:
NEW 200:
[{"message": "Added the latest versions of concept to the collection. Future updates will not be added automatically.",
"added": true, "expression":
...
```

* **json** -- full results object serialized to JSON (see `OclImportResults.to_json()`)

```
{
    "count": 348,
    "elapsed_seconds": 94.10947012901306,
    "total_lines": 348,
    "num_skipped": 0,
    "results": {
        "/orgs/DATIM-MOH-BW-FY19/collections/HTS-TST-N-MOH-HllvX50cXC0/": {
            "NEW": {
                "200": [
                    {
                        "obj_type": "Reference",
                        "text": "{\"data\": {\"expressions\": [\"/orgs/DATIM-MOH-BW-FY19/sources/DATIM-Alignment-Indicators/mappings/MAP-DATIM-HAS-OPTION-HTS_TST_N_MOH-HllvX50cXC0/\", \"/orgs/PEPFAR/sources/DATIM-MOH-FY19/concepts/HTS_TST_N_MOH/\", \"/orgs/PEPFAR/sources/DATIM-MOH-FY19/concepts/HllvX50cXC0/\", \"/orgs/DATIM-MOH-BW-FY19/sources/
```

* Notes:
  * Bulk imports are processed on behalf of the requesting user. Each line in an import file is processed separately and the user must have appropriate permissions for each line to be processed successfully.
  * The payload for POSTs should contain resources to be created (each in a new line). Note that you are able to mix multiple resource types.

### Example Request - POST
```
POST /manage/bulkimport/
```
```
{"type": "Source", "id": "JonTestSource", "short_code": "JonTestSource", "name": "Jon test source", "full_name": "Jon test source", "owner": "paynejd", "owner_type": "User", "description": "", "source_type": "Indicator Registry", "public_access": "View", "default_locale": "en", "supported_locales": "en", "custom_validation_schema": "None"}
{"retired": false, "datatype": "None", "type": "Concept", "concept_class": "Disaggregate", "source": "JonTestSource", "extras": null, "descriptions": null, "owner": "paynejd", "owner_type": "User", "external_id": "HSpL3hSBx6F", "id": "HSpL3hSBx6F", "names": [{"locale": "en", "locale_preferred": true, "external_id": null, "name": "50+, Male, Negative", "name_type": "Fully Specified"}]}
```

###  Response - POST
* In response you will receive a JSON with `status` and `task` attributes. The `task` attribute contains a UUID of the asynchronous task, which you can use to further query for the status of the task or, when processing is complete, the results of the import. For example:
```
{
    "status": "PENDING",
    "task": "2344a457-cfdf-4985-ae0f-b2797d33a1a2"
}
```

### Example Request - GET
```
GET /manage/bulkimport/?task=2344a457-cfdf-4985-ae0f-b2797d33a1a2&result=json
```

### Response - GET
* **PENDING**: If the bulk import is queued and processing has not yet begun, the response will have a status of `PENDING` (the same as above)
* **STARTED**: If the bulk import is being processed and is not yet complete, the response will have a status of `STARTED`
* If the import resulted in an error...
* If the import is complete, the response will contain the results of the import in the requested format (summary, report, or JSON)


## Import scripts
The import scripts are setup for two import use cases:
* Import file contains only the concepts or mappings to update, retire and add to a source in OCL.
* Import file represents the entirety of the concepts or mappings in a source. Resources will be updated, retired, and added according to each resource's attributes in the import file. Concepts that exist in OCL but that are not present in the import file will be retired.

The image below illustrates the actions that the import management commands perform for each concept in the import file and OCL source.

[[images/concept_import_cases.png]]

Concepts referenced in internal mappings must already exist in OCL, otherwise an exception will be raised during the import and the mapping will be skipped. For that reason, you should generally import all concepts prior to importing mappings.

### Concept Import
```
Usage: ./manage.py import_concepts_to_source
     --source [source_id]
     --token [user_auth_token]
     --create-source-version
     --retire-missing-records
     --error-output-file [validation_error_output_file]
     [concepts input file]
```

**source_id** is the _mongo_ object id of the data source that is the target of this import. Use the debug option on the web to locate the `uuid` or request the object from the API. For example, record the `uuid` field in the following request:

```
GET /orgs/WHO/sources/ICD-10/
```
```json
{
    "type": "Source",
    "uuid": "55804800525c311e7eb3856b",
    "id": "ICD-10-WHO",
    "short_code": "ICD-10-WHO",
    "name": "ICD-10-WHO",
    "full_name": "International Classification for Diseases version 10, WHO",
    "description": "ICD-10 WHO Version",
    "source_type": "External",
    "public_access": "View",
    "default_locale": "en",
    "supported_locales": ["en"],
    "website": "",
    "url": "/orgs/WHO/sources/ICD-10-WHO/",
    "versions_url": "/orgs/WHO/sources/ICD-10-WHO/versions/",
    "concepts_url": "/orgs/WHO/sources/ICD-10-WHO/concepts/",
    "active_concepts": 0,
    "owner": "WHO",
    "owner_type": "Organization",
    "owner_url": "/orgs/WHO/",
    "versions": 1,
    "created_on": "2015-06-16T12:00:00.667",
    "updated_on": "2015-06-16T12:00:00.667",
    "created_by": "WHO",
    "updated_by": "sysadmin",
    "extras": null,
    "external_id": "3f65bd34-26fe-102b-80cb-0017a47871b2"
}
```

**user_auth_token** is the API auth token for a user who has permission to edit this source.

**create-source-version (optional)** if specified, the script will create a new version of the specified source.  Existing concepts that are still active will be promoted to the new source version, and any new concept versions will originate in the new source version.  This is in contrast to the default behavior, which is to create new concept versions (if necessary) in the current latest version of the source.

**retire-missing-records** instructs the import script to retire any concepts in the source in OCL if they are not part of the import file. This flag is designed to simplify importing full dictionary imports. For example, if importing a JSON file of an updated version of a source, this flag assumes that any concepts that are not included in the new import are no longer part of the source and should be retired accordingly.

**validation_error_output_file** dictates the name of the csv file which import script will redirect validation errors to. It is optional, which will set the output file name to *bulk_import_validation_errors_YYYYMMDDHHMMSS.csv*

#### Helpful Command
This helpful httpie commands can get you to the source_id for a source quickly, followed by the import

```
# setup environment variables
source ~/shell_prep.sh
# get source version ID for CIEL
http GET $OCL_API_HOST/orgs/CIEL/sources/CIEL/ Authorization:"Token $OCL_API_TOKEN" --pretty format | grep uuid
# now call import
ocl/manage.py import_concepts_to_source --source [UUID from above] --token $OCL_API_TOKEN [source json file]
```

##### Input File

We have a tool to create the input file from the MySQL database from OMRS. See the [ocl_omrs project documentation](https://github.com/OpenConceptLab/ocl_omrs).

The input file should be a valid [JSON Lines](http://jsonlines.org/) file.  Each line should be a valid JSON representation of the input expected by:

`POST /[owner type]/[owner ID]/sources/[source ID]/concepts`

The spec is copied here for convenience:

* Input
    * **id** (required) string - unique identifier for concept, e.g. 145939019, A15.1, etc.
    * **concept_class** (required) string - classification of the concept (e.g. Diagnosis, Procedure, etc.)
    * **datatype** (optional) string - datatype for the concept (e.g. Numeric, String, Coded)
    * **names** (required) list - at least one name is required
        * **name** (required) string - 
        * **locale** (required) string - 2-character language code, e.g. "en", "es"
        * **locale_preferred** (optional) - "true" or "false", default is "false",
        * **name_type** (optional) - additional name descriptor, such as those used in SNOMED CT
    * **descriptions** (optional) list
        * **description** (required)
        * **locale** (required)
        * **locale_preferred** (optional) - default is "false"
        * **description_type** (optional) - additional descriptor, such as those used in SNOMED CT
    * **extras** (optional) JSON dictionary - additional metadata for the resource
* Notes
    * At least one name must be submitted when the concept is created in order to set the "display_name" and "display_locale" fields
    * "descriptions", "extras", and additional "names" may be submitted with the concept details, in addition to being created after the fact by posting to the sub-resource (e.g. POST /.../concepts/12845003/names/)

#### Example
* `POST /orgs/IHTSDO/sources/SNOMED-CT/concepts/`
```JSON
{
    "id": "12845003",
    "concept_class": "Laboratory Procedure",
    "datatype": "N/A",
    "names": [
        {
            "type": "ConceptName",
            "uuid": "akdiejf93jf939f9",
            "name": "Malaria smear",
            "locale": "en",
            "locale_preferred": "true",
            "name_type": "Designated Preferred Name"
        },
        {
            "type": "ConceptName",
            "uuid": "akdiejf93jf939f9",
            "name": "Malaria smear (procedure)",
            "locale": "en",
            "name_type": "Full Form of Descriptor"
        }
    ],

    "extras": {
        "UMLS_CUI": "C0200703",
        "ISPRIMITIVE": "1"
    }
}
```


##### Conditions that trigger a new concept version
* A concept is imported that did not exist in the previous source version.
* A previously existing concept is deactivated in the new source version.
* The imported version of a concept does not match the concept in the latest version of the source.

In order to be considered a "match", all of these fields must be identical:
* public_access
* concept_class
* datatype
* names
* descriptions
* extras

### Mapping Import

The mapping import management command has the same options as the concept import script:

```
Usage: ./manage.py import_mappings_to_source
     --source [source_id]
     --token [user_auth_token]
     --create-source-version
     [mappings input file]
```

**source_id** is the _mongo_ object id of the data source that these concepts below. Use the debug option on the web to locate the uuid.

**user_auth_token** is the API auth token for a user who has permission to edit this source.

**create-source-version (optional)** if specified the script will create a new version of the specified source. See documentation for concept import above for more details.

**retire-missing-records** instructs the import script to retire any mappings in the source in OCL if they are not part of the import file. This flag is designed to simplify importing full dictionary imports. For example, if importing a JSON file of an updated version of a source, this flag assumes that any mappings that are not included in the new import are no longer part of the source and should be retired accordingly.


##### Input File

The input file should be a valid [JSON Lines](http://jsonlines.org/) file.  Each line should be a valid JSON representation of the input expected by:

`POST /[owner type]/[owner ID]/sources/[source ID]/mappings`

#### Implementation Details
Mappings import is accomplished via a Django management command: ```import_mappings_to_source```, which is defined here:

https://github.com/OpenConceptLab/oclapi/blob/master/django-nonrel/ocl/oclapi/management/commands/import_mappings_to_source.py

It simply calls out to the MappingsImporter defined here:

https://github.com/OpenConceptLab/oclapi/blob/master/django-nonrel/ocl/mappings/importer.py

##### MappingsImporter

The entry point to the ```MappingsImporter``` is ```import_mappings```.  Before looping over the mappings in the input file, ```import_mappings``` does some setup work:

1. Get the latest version of the source.
2. Create a new source version (subsequent to latest), if requested.
3. Read in all the mapping IDs (if any) that exist on the latest source version.

Then it loops over the lines in the import file, calling ```handle_mapping``` on each line.

##### ```handle_mapping```

This method determines whether the mapping is an insert or an update, and takes action accordingly.  Specifically, it:

1. Creates a serializer to deserialize the mapping.
2. Raises an exception if unable to deserialize.
3. Deserializes the mapping in memory.
4. Determines if the mapping is an insert or an update:

```
            query = Q(parent_id=self.source.id, map_type=mapping.map_type, from_concept=mapping.from_concept)
            if mapping.to_concept:
                query = query & Q(to_concept=mapping.to_concept)
            else:
                query = query & Q(to_source_id=mapping.to_source.id, to_concept_code=mapping.to_concept_code, to_concept_name=mapping.to_concept_name)
            mapping = Mapping.objects.get(query)
```

This odd bit of logic is constructing a Django queryset based the type of mapping we're dealing with:
* Always start with the source ID, map type & from_concept
* If it's an internal mapping, include the to_concept
* If it's an external mapping, include the to_source, to_concept_code & to_concept_name

If ```Mapping.objects.get(query)``` raises ```DoesNotExist```, then we treat this as an insert operation (i.e. call ```add_mapping```).  If it does exist, we make sure its ID is included in the list we set aside earlier, and call ```update_mapping```.

##### ```add_mapping```
This operation merely deserializes the mapping, and persists the result.

##### ```update_mapping```
This operation computes a diff between the new mapping and the existing one, and applies any updates it finds.  The diff operation is defined here:

https://github.com/OpenConceptLab/oclapi/blob/master/django-nonrel/ocl/mappings/models.py#L260

NOTE: I'm not sure why this method treats ```retired``` as a special case.  This might be an artifact of the concept import implementation, and is probably worth looking into.

The last thing we do here before returning is remove the mapping ID from the list we set aside earlier (i.e. mark it as "seen").  Anything left over in this list upon completion of the main loop is considered "unseen" and will be deactivated.  That's what's happening in the loop that starts here:

https://github.com/OpenConceptLab/oclapi/blob/master/django-nonrel/ocl/mappings/importer.py#L69


### How to import

#### Using SSH and running import script directly on server
* Login to machine with root credentials
* `cd ~/oclapi/ocl`
* Now you are ready to run one of the import commands -- note that there are additional docker commands that may be useful below

#### Import with indexing in the end
* Import concepts
```
docker-compose run -d --name ocl_import ocl_api bash -c "python manage.py import_concepts_to_source --source <source unique id from mongo db> --token <root_auth_token> <json_file_name> && echo y | python manage.py update_index"
```
* Import mappings
```
docker-compose run -d --name ocl_import ocl_api bash -c "python manage.py import_mappings_to_source --source <source unique id from mongo db> --token <root_auth_token> <json_file_name> && echo y | python manage.py update_index"
```

#### Import with inline indexing
* Import concepts:
```
docker-compose run -d --name ocl_import ocl_api bash -c "python manage.py import_concepts_to_source --source <source unique id from mongo db> --token <root_auth_token> --inline-indexing true <json_file_name>"
```
* Import mappings:
```
docker-compose run -d --name ocl_import ocl_api bash -c "python manage.py import_mappings_to_source --source <source unique id from mongo db> --token <root_auth_token> --inline-indexing true <json_file_name>"
```

#### Additional notes on performing the imports
* It is possible to disable validation during import by using the DISABLE_VALIDATION=True flag, e.g.:
```
docker-compose run -d --name ocl_import_concepts ocl_api bash -c "DISABLE_VALIDATION=True python manage.py import_concepts_to_source --source [source_uuid] --token [user_api_token] [import_filename] && echo y | python manage.py update_index"
```
* Follow the import logs: `docker logs -f ocl_import`
* To remove an existing ocl_import container (if it already exists): `docker rm ocl_import`
* Stop the import: `docker stop ocl_import`
* Resume the import (if stopped): `docker start ocl_import`
* All organizations and sources, including those referenced in mappings or collections, must already exist in OCL before running this script. Make sure you've already created the organizations and sources beforehand.
## Overview
OCL provides a an `export` endpoint for sources and collections that provides access to create, get, and delete cached exports of source and collection versions. A last updated date is included in the response header of files, which can be used to fetch only the diff between the export and the latest version of the source or collection.

### Results from Discussion
* Maximum limit=500 for all GET requests - error if limit is set to an amount above that
* Paging needs to be supported for GET source details with includeMappings and includeConcepts set to true
* Source versions
  * Add support for "released" URL parameter to source versions GET request (e.g. GET /orgs/CIEL/sources/CIEL/versions/?released=true)
  * Add default sort of created_on descending for source versions
  * Goal is that a subscription client could get the most recent published source version using the following: GET /orgs/CIEL/sources/CIEL/versions/?limit=1&released=true


## Working with full, cached exports
* Endpoint:
```
/orgs/[:org]/sources/[:source]/[:sourceVersion]/export/
/users/[:user]/sources/[:source]/[:sourceVersion]/export/
/user/sources/[:source]/[:sourceVersion]/export/
```
* Examples:
  * /orgs/CIEL/sources/CIEL/v2.2/export/
* Supported HTTP Verbs:
  * POST - triggers OCL to create / recreate export file
  * GET - returns the file if its ready; triggers creation of file if it doesn't exist; returns different status/error codes based on the result
  * HEAD - returns whether file exists
  * DELETE - deletes the export file
* Request header:
  * `Authorization: Token ...`
  * Format/filetype - 'application/zip'
* Parameters - NONE
* Response header:
  * all the normal stuff, plus...
  * format/filetype - 'application/zip'
  * "lastUpdated" of the content (e.g. concepts/mappings) inside the export - this is required so that the user can request a diff to get to the latest version
  * datetime info of when the file was created 
* Response - same as the current export
* Filename - suggested naming: relative url of the source version plus the datetime of the last updated content



## Source subscription process
* Get the latest version info for a source
```
GET /orgs/CIEL/sources/CIEL/versions/?limit=1&released=true
```
* Get the full export of the latest version. The response header will include a `lastUpdated` field that should be captured.
```
GET /orgs/CIEL/sources/CIEL/v2.2/export/
```
* Fetch all updates to the source that are more recent than `lastUpdated`:
```
GET /orgs/CIEL/sources/CIEL/?includeMappings=true&includeConcepts=true&includeRetired=true&limit=0&updatedSince=[lastUpdated]
```
* To grab the diff between a newer version of the source (rather than the latest):
```
GET /orgs/CIEL/sources/CIEL/v2.3/?includeMappings=true&includeConcepts=true&includeRetired=true&limit=0&updatedSince=[lastUpdated]
```

## Useful HTTPie commands

You can use httpie (installed on the server) to start/check export:
```
http HEAD $OCL_API_HOST/orgs/CIEL/sources/CIEL/55497986525c3173c33d2c4a/export/ Authorization:"Token $OCL_API_TOKEN" --print HBhb
http GET $OCL_API_HOST/orgs/CIEL/sources/CIEL/55497986525c3173c33d2c4a/export/ Authorization:"Token $OCL_API_TOKEN" --print HBhb
```


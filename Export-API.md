## Overview
OCL provides a an `export` endpoint for sources and collections that provides access to create, get, and delete cached exports of source and collection versions. A last updated date is included in the response header of files, which can be used to fetch only the diff between the export and the latest version of the source or collection.

### Questions for Discussion
* If new mappings are added to the latest version of a source and then an export is recreated, will the recreated export be different than the original one? i.e. include the new mappings?
  * How are mappings stored in source versions?
* What is the correct format/filetype field to include in the request/response headers?
* What is the best way to handle a request that has too many results that its going to break? How do we fail gracefully?
* How do we allow an administrator to still export a diff if its too large to export via an HTTP request? e.g. can we still trigger this to be processed in the celery environment? Can we do this via the API? Creating diffs between versions is important and not currently supported.
* How do we get the latest version info for a source only? e.g. `GET /orgs/CIEL/sources/CIEL/versions/?limit=1` Is there a way to sort this?

## Working with full, cached exports
* Endpoint:
```
/orgs/[:org]/sources/[:source]/[:sourceVersion]/export/
/users/[:user]/sources/[:source]/[:sourceVersion]/export/
/user/sources/[:source]/[:sourceVersion]/export/
```
* Examples:
  * /orgs/CIEL/sources/CIEL/v2.2/export/
  * /orgs/PIH/collections/BasicHaitiConcepts/v1.0/export/
* Supported HTTP Verbs:
  * POST - triggers OCL to create / recreate export file
  * GET - returns the file if its ready; triggers creation of file if it doesn't exist; returns different status/error codes based on the result
  * HEAD - returns whether file exists?
  * DELETE - deletes the export file
* Request header:
  * `Authorization: Token ...`
  * `Compress: true`
  * Format/filetype - ??
* Parameters - NONE? Should "includeRetired" be supported?
* Response header:
  * all the normal stuff, plus...
  * format/filetype
  * datetime/expiry info on the export file
  * lastUpdated of the content inside the export (e.g. concepts/mappings) - this is required so that the user can request a diff to get to the latest version
* Response - same as the current export format

## Source subscription process
* Get the latest version info for a source
```
GET /orgs/CIEL/sources/CIEL/versions/?limit=1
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

<hr>

## OLD - Overview
OCL provides a generic export API to request long-running GET requests as background processes. The user will create an export by passing the desired export request as the body of a POST to /exports/, which returns an export UUID. The user can then check GET /exports/[:export-uuid] to determine the status of the export. When it is done processing, the status will be set to "Complete" and a "download_url" will be provided.

### OLD - Questions for Aaron
* Does it make sense to use the API to actually download the file as well? This would allow us to secure the export behind a Token, to track downloads, and then we could delete it after the request, otherwise we'll have to setup a cron job to delete old exports. What do you think?


## OLD - Request Export
* Submit a request for an export
```
POST /exports/
```
* Headers
  * **Authorization** string (required) - e.g. `Authorization: Token your_token_goes_here`
  * **Compress** boolean (required) - set to `true`; e.g. `Compress: true`
* Input
  * **request_url** string (required) - the relative or fully specified URL of the request; this url must point to the same server on which the request is being requested
* Notes
  * This operation will create a new export that will perform a GET request using the provided `request_url` as a background process. It returns the ID of the export so that the user can check the status of export being prepared.
  * The request headers will be repeated for the actual export request

### Example
* `POST /export/`
```json
{
    "request_url": "/orgs/COLUMBIA/sources/CIEL/?includeConcepts=true&includeMappings=true&limit=0&includeRetired=true"
}
```

### Response
* Status: 201 Created
* Location: http://api.openconceptlab.com/exports/1234567890/
```json
{
    "type": "export",
    "uuid": "1234567890",
    "request_url": "/orgs/COLUMBIA/sources/CIEL/?includeConcepts=true&includeMappings=true&limit=0&includeRetired=true",
    "status": "Processing",
    "created_on": "2008-01-14T04:33:35Z",
    "created_by": "johndoe"
}
```


## OLD - Get export status
* Request the status of an export
```
GET /exports/[:export-uuid]/
```
* Parameters
  * None
* Notes
  * The Authentication Token of the requesting user must match the user that created the original export request
  * Possible status values:
    * "Processing" - export is being processed so check back later
    * "Complete" - the export is ready for download; "completed_on" is set with the date/time that processing was completed; "download_url" is set with the link to the export
    * "Error" - an error occurred and the export could not be processed; "completed_on" is set with the date/time that processing stopped; "error_message" is set with a description of the error that occurred

### Example Request
```
GET /exports/1234567890/
```

### Response
* If still processing:
```
Status: 200 OK
```
```json
{
    "type": "export",
    "uuid": "1234567890",
    "request_url": "/orgs/COLUMBIA/sources/CIEL/?includeConcepts=true&includeMappings=true&limit=0&includeRetired=true",
    "status": "Processing",
    "created_on": "2008-01-14T04:33:35Z",
    "created_by": "johndoe"
}
```

* If complete:
```
Status: 200 OK
```
```json
{
    "type": "export",
    "uuid": "1234567890",
    "request_url": "/orgs/COLUMBIA/sources/CIEL/?includeConcepts=true&includeMappings=true&limit=0&includeRetired=true",
    "status": "Complete",
    "download_url": "http://www.openconceptlab.com/exports/downloads/my_download_file.zip",
    "completed_on": "2008-01-14T04:51:00Z",
    "created_on": "2008-01-14T04:33:35Z",
    "created_by": "johndoe"
}
```

* If an error occurred:
```
Status: 200 OK
```
```json
{
    "type": "export",
    "uuid": "1234567890",
    "request_url": "/orgs/COLUMBIA/sources/CIEL/?includeConcepts=true&includeMappings=true&limit=0&includeRetired=true",
    "status": "Error",
    "error_message": "Customized error message and code should be provided here",
    "completed_on": "2008-01-14T04:51:00Z",
    "created_on": "2008-01-14T04:33:35Z",
    "created_by": "johndoe"
}
```

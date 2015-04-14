## Table of Contents

** IMPORTANT **
This page is out of date? See [Export API instead](https://github.com/OpenConceptLab/oclapi/wiki/Export-API)
**Overview**
* [Overview](exporting-and-subscriptions#overview)
* [Export](exporting-and-subscriptions#export)
* [Example Export Request](exporting-and-subscriptions#example-export-request)
* [Example Response](exporting-and-subscriptions#example-response)


## Overview
OCL provides functionality to export sources and their concepts and mappings as a zipped JSON file, which can be used for backup or to import into other systems, such as OpenMRS. Exports can be filtered to only include results that have been updated since a specified timestamp, which makes them suitable for a subscription service.


## Export
* OCL exposes URL to retrieve the details for `sources`:
    * Latest: GET /orgs/COLUMBIA/sources/CIEL/concepts/
    * Specific Version: GET /orgs/CIEL/sources/CIEL/v1.2/concepts/
* The "includeConcepts" and "includeMappings" parameters request that details for `concepts` and `mappings` are also included:
    * GET /orgs/COLUMBIA/sources/CIEL/?includeConcepts=true&includeMappings=true
* The following URL parameters can be used to control which concepts are returned:
    * **updatedSince** - ISO 8601 timestamp (e.g. `2011-11-16T14:26:15Z`)
    * **includeRetired** - default = false; set to true to include retired concepts
    * **limit** - set limit=0 to disable paging and retrieve all results
    * Standard URL parameters, such as "q", "datatype", etc. may also be used
* The "Compress" request header is used to receive a zip file instead of JSON:
    * **Compress** - default = false; set to true to receive a zip file (e.g. add "Compress: true" to the header)
* Using a HEAD request, it is possible to determine if new `concepts` or `mappings` are available. For example:
    * HEAD /orgs/COLUMBIA/sources/CIEL/concepts/?updatedSince=[timestamp]
    * HEAD /orgs/COLUMBIA/sources/CIEL/concepts/?updatedSince=[timestamp]


## Example Export Request
* For the first initial export, request all concepts and mappings (remember to set "Compress: true" header):
```
GET /orgs/COLUMBIA/sources/CIEL/?includeConcepts=true&includeMappings=true&limit=0&includeRetired=true
```
* For all subsequent requests, use the "updatedSince" parameter to receive only the updated resources:
```
GET /orgs/COLUMBIA/sources/CIEL/?includeConcepts=true&includeMappings=true&limit=0&includeRetired=true&updatedSince=2015-01-01T00:00:01Z
```


## Example Response
```
{
   "type": "Source",
   ...
   "concepts": [
      ...      # All concept results go here
   ],
   "mappings": [
      ...      # All mapping results go here
   ]
}
```


## OpenMRS Subscription
Suggested OpenMRS module functionality:
* After installing the module, the user would point the module to "subscribe" to a single source or collection on OCL via a specific URL provided on OCL. The URL would look something like this:
```
GET /orgs/COLUMBIA/sources/CIEL/?includeConcepts=true&includeMappings=true&limit=0&includeRetired=true
```
* The user would also enter their authentication token into the OpenMRS module - a user's authentication token is available in the user profile page
* The user would set a schedule (e.g. monthly) for checking for updates and synchronizing
* The first scheduled or manually triggered synchronization:
    * The module would "check for updates" using a HEAD request to the specified subscription URL, passing the user authentication token
    * If updates are available (i.e. if there are concepts or mappings in the source), the module will request a compressed export of the source
    * OCL will provide a zipped text file of the JSON representation of all concepts/mappings in the subscribed source (concepts/mappings may be filtered based on the parameters used)
    * The module would iterate through the concepts and mappings in the JSON file, compare the "external_id" of each resource to the local concept dictionary - if it exists, it overwrites; if not, new resource. 
    * The module may create a new mapping for concepts that it creates based on the short-code of its source and its concept ID - this can be used to identify that the concept came from a source on OCL
    * The module stores the timestamp of the export from OCL
* Subsequent scheduled or manually triggered synchronization:
    * The module checks for updates - the same as above, except that it adds the "updatedSince" parameter with the timestamp of the previous export; "includeRetired" should also be used to fetch any concepts that have been retired since the last sync
  * All else is the same as above, with the possible exception of a newly retired concept - does OpenMRS retire the concept? Delete the concept?


## Old Export Documentation
* OCL exposes URLs to get all concepts from a source or collection:
  * Sources:
    * Latest: GET /orgs/CIEL/sources/CIEL/concepts/
    * Specific Version: GET /orgs/CIEL/sources/CIEL/v1.2/concepts/
  * Collections:
    * Latest: GET /orgs/CIEL/collections/StarterSet/concepts/
    * Specific Version: GET /orgs/CIEL/collections/MaternalHealthSubset/v1.1/concepts/
* The following URL parameters can be used to control which concepts are returned:
    * updated_since - ISO 8601 timestamp (e.g. `2011-11-16T14:26:15Z`)
    * include_retired - default = false; set to true to include retired concepts
    * Standard URL parameters, such as "q", "datatype", etc. may also be used
    * limit - set limit=0 to disable paging and retrieve all results
* The "Compress" request header is used to receive a zip file:
    * Compress - default = false; set to true to receive a zip file (e.g. add "Compress: true" to the header)
* Using a HEAD request, it is possible to determine if new concepts are available. For example:
    * HEAD /orgs/CIEL/collections/StarterSet/v1.1/concepts/?updatedSince=[timestamp]
* OCL supports atom feeds at the level of concepts, sources, and collections that can be used to get more detailed information about changes to concepts


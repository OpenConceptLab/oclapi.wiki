## Table of Contents
**Overview**
* [Overview](exporting-and-subscriptions#overview)



## Overview
OCL provides functionality to export a list of concepts as a zipped JSON file. By limiting filtering the export to concepts that have been updated since a specific timestamp, the export file may be used as part of a subscription service.

## Export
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
* The "compress" request header is used to receive a zip file:
    * compress - default = false; set to true to receive a zip file
* To get a full export, set compress=true, which will automatically disable pagination.
* Using a HEAD request, it is possible to determine if new concepts are available. For example:
    * HEAD /orgs/CIEL/collections/StarterSet/v1.1/concepts/?updatedSince=[timestamp]
* OCL supports atom feeds at the level of concepts, sources, and collections that can be used to get more detailed information about changes to concepts


## Example Export Request


## OpenMRS Subscription

Suggested OpenMRS module functionality:
* After installing the module, the user would point the module to "subscribe" to a single source or collection on OCL via a specific URL provided on OCL
* The user would also enter their authentication token into the OpenMRS module
* The user would setup a schedule for checking for updates and synchronizing
* The first scheduled or manually triggered synchronization:
  * The module would "check for updates" using a HEAD request to the specified subscription URL, passing the user authentication token, and setting the "compress" parameter
  * OCL would provide a zipped text file of the JSON representation of all active concepts in the subscribed source/collection (also set includeRetired=true if retired concepts are also needed locally)
  * The module would iterate through the concepts in the JSON file, compare the UUID of each concept to the local concept dictionary - if it exists, it overwrites; if not, new concept; The module creates a new mapping for the concept using the short-code of the source/collection and the concept from the collection/source
  * The module stores the timestamp of the export from OCL
* Subsequent scheduled or manually triggered synchronization:
  * The module checks for updates - the same as above, except that it adds the "updatedSince" parameter with the timestamp of the previous export; "includeRetired" should also be used to fetch any concepts that have been retired since the last sync
  * All else is the same as above, with the possible exception of a newly retired concept - does OpenMRS retire the concept? Delete the concept?
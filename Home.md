The Open Concept Lab API is an open definition for searching concepts and sharing and updating data dictionaries. A cloud-based instance will be available at <http://www.openconceptlab.org>. This is the Technical Documentation for the API. 

> NOTE: This page is out of date. The latest version of the API specification is currently under development in the [[Quick Reference]] page.

## Implementation Notes
* All dates should follow ISO 8601 and be in UTC. Ex: `2011-11-16T14:26:15Z`
* All field/properties should follow the `camelCasing` convention
* Use UTF-8 encoding

## API Endpoint
1. `www.openconceptlab.org/api/v1/` OR `api.openconceptlab.org/v1/` - haven't decided which yet

## OCL REST Resources
The API exposes the following resources:
* `/classes` - Concept classes (e.g. symptom, finding, procedure, drug, diagnosis, etc.)
* `/collections` - Concept subsets
* `/concepts` - Access to all concepts/terms/indicators in all sources
* `/datatypes` - Concept datatypes (e.g. numeric, text, coded, percentage, etc.)
* `/mappings` - A mapping between 2 concepts of the same or different sources
* `/maptypes` - Defines relationship between two concepts/terms (e.g. "same as", "narrower than")
* `/orgs` - Group of one or more users that can own sources and collections
* `/sources` - Any source of concepts/terms/indicators (OpenMRS dictionary, reference dictionary e.g. ICD-10 or SNOMED, indicator repository e.g. WHO Indicator and Measurement Registry)
* `/stars` - User stars for concepts, collections, and repository resources
* `/tags` - Unstructured tags for `sources`, `collections`, and `concepts`
* `/users` - OCL user

Postponed resources:
* `/comments` - Comments on a concept or collection

A catalog of the available resources is available here:
* `/catalog`

## Pagination and Limiting the Number of Returned Results
Which results are returned can be controlled using the `count` and `startIndex` parameters as follows:
* `count` - set the number of results returned in a request; default=50
* `startIndex` - set the index of the first result returned; default=0

Examples:
```
# Fetch the first 20 results
GET /concept?q=malaria&count=20

# Fetch the next 20 results
GET /concept?q=malaria&count=20&startIndex=20
```


## Sorting
Results may be sorted based on a single field using the `sortAsc` and `sortDesc` parameters. Note that not all fields supported for sorting. The documentation for each resource indicates which fields are supported.
* `sortAsc` - sort ascending
* `sortDesc` - sort descending

```
GET /source/?sortAsc={property1}
```


## Filters
Results may be filtered by most fields using the {field_name}={filter_value} parameter. Read the documentation for each resource for information about which field-level filters are supported.

Results may also be filtered by certain common metadata, including:
* updatedSince



## Resource Representation and Fields Lists

The `default` representation of a resource is returned when fetching a single object. Web service calls that result in a list of objects use the `reference` representation. `full` and `custom` representations are also supported. Use the `fields` parameter to provide a custom field list.

* **Reference** - Returns a limited amount of information for an object, which must include at minimum the uuid, display name, and url. Specific resources may return additional fields. Set `fields=ref` to explicitly request this representation.
```
GET /source/12345?fields=ref
```
* **Default** - Returns most fields of the object along with references (in the `ref` format) to linked resources. Default is returned when the `fields` parameter is not used.
```
GET /source/12345
```
* **Full** - Returns all fields of an object. Set `fields=*` to request this representation.
```
GET /source/12345?fields=*
```
* **Custom** - Choose a custom list of fields to 
```
GET /source/12345?fields=id,name,type
```

When a resource is referenced inside another returned object, the `reference` representation is used, unless the resource's name is guaranteed unique and is the primary means of identification. Currently, the following resources can be referred to using the UUID or the text-based code: 

* `source` - e.g. "snomed" instead of "ud7890d-3948cd9e-f938"
* `class` - e.g. "Diagnosis"
* `datatype` - e.g. "Integer"
* `maptype` - e.g. "same as"


## Common Attributes

All resources have the following attributes:

* `uuid` - Universally unique identifier for the resource
* `url` - RESTful URL to the resource
* `display` - Preferred display name based on current locale (default 'en')
* `displayLocale` - Locale of the display name
* `retired` - Retired status of the resource (true/false)
* `properties` - Optional dictionary of additional resource properties
* `auditInfo` - Audit info of the resource, including `creator`, `dateCreated`, `changedBy`, and `dateChanged`
* `resourceVersion` - Version of the OCL data model with which the returned resource corresponds


## Response Codes
###HTTP Status Codes
* `200 OK` - All Indicates that the specified action was successfully completed. A 200 response indicates that the registry did successfully perform the operation and the response contains the final result of the action.
* `201 Created` - Indicates that a request was successful and as a result, a resource has been created
* `401 Unauthorized` - Raised when the client attempts to perform an operation against a resource which requires authorization. This error code indicates a challenge for client credentials.
* `403 Forbidden` - Indicates that the client does not have the necessary permission to perform the specified operation against the requested resource.
* `404 Not Found` - Indicates that a resource was not found or is not available.
* `405 Not Allowed` - Indicates that the requested operation is not allowed on the current resource (for example: DELETE on a collection)
* `409 Conflict` - Indicates that the facility registry has detected a conflict in the operation and has refused to perform the operation.
* `410 Gone` - Indicates that a resource did exist but has been permanently removed.
* `500 Internal Server Error` - Indicates that the server encountered an error while attempting to execute the desired action.

### Success
Success differ from errors in that their body may not be a simple response object with a code and a message. The headers however are consistent across all calls:
* `GET`, `PUT`, `DELETE` returns `200 OK` on success
* `POST` returns `201 Created` on success


### Error

Error responses are simply returning standard [HTTP error codes](http://www.w3.org/Protocols/rfc2616/rfc2616-sec10.html) along with some additional information:

* The error code is sent back as a status header,
* The body includes an object describing both the code and message (for debugging and/or display purposes),
For example, for a call with when the resource is not found:

```
Status: 404 Not Found
```

```
{
code: 404 Not Found,
message: 'Resource not found'
}
```


## Response Formats
All API support JSON, although specific resources may support additional formats. JSON is used unless an alternative format is specified in the header. An error occurs if an unsupported format is requested.


## Versioning
API Documentation follows [semantic versioning](http://semver.org/).

API documentation revisions will be assigned a unique version number in the format MAJOR.MINOR.REVISION. These version numbers follow semantic versioning pattern whereby:
* **REVISION** is incremented for revisions to a MINOR version. These changes represent nonfunctional changes to the API.
* **MINOR** version numbers are incremented when new functionality is introduced which is backwards compatible with existing functionality in the MAJOR version. MINOR versions numbers are semantically compatible with previous MINOR versions.
* **MAJOR** version numbers are incremented when new functionality is introduced which is semantically incompatible with previous versions.

All prior versions still supported by the code should be exposed by its own URL.


## Previous Versions
* [February 2013 - First API draft](https://github.com/OpenConceptLab/oclweb/wiki/API-Documentation)


## Reference Material
* [OpenMRS REST API Documentation](https://wiki.openmrs.org/display/docs/REST+Web+Service+Resources)
* [FRED v1.0 API](http://facilityregistry.org/)
* [FRED v0.9 API](http://facility-registry-api.readthedocs.org/en/latest/api_specifications.html#core-properties)
* [Twilio REST API Documentation](http://www.twilio.com/docs/api/rest)
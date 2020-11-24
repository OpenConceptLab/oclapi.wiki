# Product Master User Guide

## API Endpoint

* `http://product-master.health.gov.mw/`

## OCL REST Resources

The API exposes the following resources:

* **Products**

* **FHIR Products**
  * The products but in FHIR format

## Pagination and Limiting the Number of Returned Results

Which results are returned can be controlled using the `limit` and `page` parameters as follows:

* `pageSize` - default=10; set the number of results returned in a request. Set limit=0 to return all results.
* `page` - default=1; set the page number of the results returned

Examples:

```bash
# Fetch the first 15 results
GET /products/?pageSize=15

# Fetch the next 15 results
GET /products/?&pageSize=15&page=2
```

## Filters

* Results may be filtered by name using the name={value} under index routes.

* Results may be filtered by system/source using the system={value} under GET /products/:id routes.

Examples:

```bash
# Match products by name
GET /products/?pageSize=10&page=2&name=rhze

# Get a product from a particular system
GET /products/?system=DHIS2
```

## FHIR

* Products may also be returned as FHIR Concept Maps. [FHIR Concept Map](https://www.hl7.org/fhir/conceptmap.html)
* These can be founder under <http://product-master.health.gov.mw/api/v1/fhir>

## Response Codes

### HTTP Status Codes

* `200 OK` - All Indicates that the specified action was successfully completed. A 200 response indicates that the registry did successfully perform the operation and the response contains the final result of the action.
* `201 Created` - Indicates that a request was successful and as a result, a resource has been created
* `204 No Content` - Indicates that the request was received and that no content was returned
* `401 Unauthorized` - Raised when the client attempts to perform an operation against a resource which requires authorization. This error code indicates a challenge for client credentials.
* `403 Forbidden` - Indicates that the client does not have the necessary permission to perform the specified operation against the requested resource.
* `404 Not Found` - Indicates that a resource was not found or is not available.
* `500 Internal Server Error` - Indicates that the server encountered an error while attempting to execute the desired action.

### Success

Success differ from errors in that their body may not be a simple response object with a code and a message. The headers however are consistent across most calls:

* `GET` returns `200 OK` on success

### Error

Error responses are simply returning standard [HTTP error codes](http://www.w3.org/Protocols/rfc2616/rfc2616-sec10.html) along with some additional information:

* The error code is sent back as a status header
* The body includes an object describing both the code and message (for debugging and/or display purposes),
For example, for a call with when the resource is not found:

```http
Status: 404 Not Found
```

```json
{
  "code": "404 Not Found",
  "message": "Resource not found"
}
```

## Response Formats

* JSON is used for all responses by default.

## API Versioning

API Documentation follows [semantic versioning](http://semver.org/).

API documentation revisions will be assigned a unique version number in the format MAJOR.MINOR.REVISION. These version numbers follow semantic versioning pattern whereby:

* **REVISION** is incremented for revisions to a MINOR version. These changes represent nonfunctional changes to the API.
* **MINOR** version numbers are incremented when new functionality is introduced which is backwards compatible with existing functionality in the MAJOR version. MINOR versions numbers are semantically compatible with previous MINOR versions.
* **MAJOR** version numbers are incremented when new functionality is introduced which is semantically incompatible with previous versions.

As new major versions of the code are released, prior versions will continue to be supported as long as they are still supported by the code.

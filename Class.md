The API exposes a representation of concept classes. Classes are normalized across sources.

**URI :** `/rest/v1/class`

### Core Properties
```
uuid
url
display
name
description
retired
dateCreated
lastUpdated
sources           # Indicates the sources in which the class is used
properties        # e.g. hl7Code, link
```

### URIs
URL | Description | Response Code
--- | --- | ---
`GET rest/v1/class` | Get/search all active concept classes in the various sources of concepts | OK / Success <br> Not Found
`GET rest/v1/class?source={source}` | Get/search all active concept classes in the specified source | OK / Success <br> Not Found
`GET rest/v1/class/{uuid}` | Shows all details of a concept identified by the uid in CIEL (Default Pages=100) | OK / Success <br> Not Found
`POST rest/v1/class/` | Creates a new class to the CIEL dictionary stack. <br> The message must have a name as a minimum | OK / Success <br> Not Found <br> Duplicate
`PUT rest/v1/class/{uuid}` | Updates a class existing in the active source specified by the uuid | OK / Success <br> Not Found
`DELETE rest/v1/class/{uuid}?!purge`  | Retire/Void a class specified by the uid | OK / Success <br> Not Found
`DELETE rest/v1/class/{uid}?purge`  | Delete a class specified by the uid | OK / Success <br> Not Found

### Representations
GET ref | GET Default | GET full | POST create | POST update
--- | --- | --- | --- | --- |
uuid  <br> display <br> links | uuid <br> display <br> name <br> description <br> retired <br> links<br> resourceVersion | uuid <br> display <br> name <br> description <br> retired <br> links<br> resourceVersion <br> auditInfo | name <br> description | name <br> description

### Output Samples
```
{
  "class": [
    {
      "uuid" : "ASDSSFSFEFrvgeqr34e34we",
      "url" : "http://api.openconceptlab.org/rest/class/ASDSSFSFEFrvgeqr34e34we"
      "name" : "Test",
      "description" : "Acquired during patient encounter",
      "retired" : "true",
      "dateCreated" : "12/12/2012" (dd/mm/yyyy),
      "lastUpdated" : "12/12/2012" (dd/mm/yyyy),
      "sources": [
        "ciel",
        "pih",
        "ampath",
        "snomed"
      ],
      "properties": [
         "hl7Code": "9393",
         "link": "http://www.loinc.org"
       ]
     }
   ]
}
```
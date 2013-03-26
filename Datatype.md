The API exposes a representation of datatypes. Datatypes are normalized across sources.

**URI :** `/rest/v1/datatype`

### Core Properties
```
uuid
url
display
names            # synonyms, abbreviations, etc.
description
retired
dateCreated
lastUpdated
sources          # Indicates sources in which datatype is used
```

### URIs
URL | Description | Response Code
--- | --- | ---
`GET /rest/v1/datatype` | Get/search active datatypes | OK / Success <br> Not Found
`GET /rest/v1/datatype?source={source}` | Get/search active datatypes in the specified source | OK / Success <br> Not Found
`GET /rest/v1/datatype/{uuid}` | Fetch the specified datatype | OK / Success <br> Not Found
`PUT /rest/v1/datatype/{uuid}` | Updates the specified datatype | OK / Success <br> Not Found
`DELETE /rest/v1/datatype/{uuid}?!purge` | Retire/Void a datatype specified by the uid | OK / Success <br> Not Found
`DELETE /rest/v1/datatype/{uuid}?purge`  | Delete a datatype specified by the uid | OK / Success <br> Not Found
`POST /rest/v1/datatype/` | Creates a new datatype <br> The message must have a name as a minimum | OK / Success <br> Not Found <br> Duplicate

### Representations
GET ref | GET Default | GET full | POST create | POST update
--- | --- | --- | --- | --- |
uuid  <br> display <br> links | uuid <br> display <br> name <br> description <br> retired <br> links<br> resourceVersion | uuid <br> display <br> name <br> description <br> retired <br> links<br> resourceVersion <br> auditInfo | name <br> description | name <br> description

### Output Samples
```
{
  "datatype": {
      "uuid" : "ASDSSFSFEFrvgeqr34e34we",
      "url" : "http://api.openconceptlab.org/rest/v1/datatype/ASDSSFSFEFrvgeqr34e34we"
      "display" : "Numeric",
      "names": [
        "NM"
      ]
      "description" : "Numeric value including integer or float value",
      "retired" : "true",
      "dateCreated" : "12/12/2012" (dd/mm/yyyy),
      "lastUpdated" : "12/12/2012" (dd/mm/yyyy),
      "sources": [
        "ciel",
        "pih",
        "ampath",
        "loinc"
      ],
      "properties": [
         "hl7Abrreviation": "NM",
         "link": "http://www.hl7.org"
      ]
   }
}

```
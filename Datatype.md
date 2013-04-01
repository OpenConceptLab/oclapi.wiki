The API exposes a representation of datatypes. Datatypes are normalized across sources.

**URI :** `/rest/v1/datatype`

### Core Properties
```
uuid
url
display          # Preferred display name based on current locale
names            # All names, synonyms for different locales
descriptions     # All description for different locales
sources          # Indicates sources in which datatype is used
retired
dateCreated
lastUpdated
properties       # Additional custom properties, e.g. hl7Code, links, etc.
```



### Representations
GET ref | GET Default | GET full | POST create | POST update
--- | --- | --- | --- | --- |
uuid  <br> url <br> display | uuid <br> url <br> display <br> names <br> descriptions <br> sources <br> retired <br> dateCreated <br> lastUpdated <br> properties | uuid <br> url <br> display <br> names <br> descriptions <br> sources <br> retired <br> dateCreated <br> lastUpdated <br> properties <br> resourceVersion <br> auditInfo | name <br> description | name <br> description


### URIs
URL | Description | Response Code
--- | --- | ---
`GET /rest/v1/datatype` | Get/search active datatypes | OK / Success <br> Not Found
`GET /rest/v1/datatype?source={source}` | Get/search active datatypes in the specified source | OK / Success <br> Not Found
`GET /rest/v1/datatype/{uuid}` | Fetch the specified datatype | OK / Success <br> Not Found
`POST /rest/v1/datatype/` | Creates a new datatype <br> The message must have a name as a minimum | OK / Success <br> Not Found <br> Duplicate
`PUT /rest/v1/datatype/{uuid}` | Updates the specified datatype | OK / Success <br> Not Found
`DELETE /rest/v1/datatype/{uuid}?!purge` | Retire/Void a datatype specified by the uid | OK / Success <br> Not Found
`DELETE /rest/v1/datatype/{uuid}?purge`  | Delete a datatype specified by the uid | OK / Success <br> Not Found



### Output Samples
```
{
  "datatype": {
      "uuid" : "ASDSSFSFEFrvgeqr34e34we",
      "url" : "http://api.openconceptlab.org/rest/v1/datatype/ASDSSFSFEFrvgeqr34e34we"
      "display" : "Numeric",
      "names": [
        { "name": "Numeric",
          "locale": "en",
          "preferred": "True"
        },
        {
          "name": "NM",
          "locale": "en",
          "preferred": "False"
        }
      ],
      "descriptions" : [
        { "description": "Numeric value including integer or float value",
          "locale": "en",
          "preferred": "True"
        }
      ],
      "sources": [
        "ciel",
        "pih",
        "ampath",
        "loinc"
      ],
      "retired": "true",
      "dateCreated": "2011-11-16T14:26:15Z",
      "lastUpdated": "2011-11-16T14:26:15Z",
      "properties": [
         "hl7Abrreviation": "NM",
         "link": "http://www.hl7.org"
      ]
   }
}
```
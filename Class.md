The API exposes a representation of concept classes. Classes are normalized across sources.

**URI :** `/rest/v1/class`

### Core Properties
```
uuid
url
display           # Preferred display name based on current locale
names             # All names/synonyms for different locales
descriptions      # All descriptions and different locales
sources           # Indicates the sources in which the class is used
retired
dateCreated
lastUpdated
properties        # Additional custom properties, e.g. hl7Code, link
```


### Representations
GET ref | GET Default | GET full | POST create | POST update
--- | --- | --- | --- | --- |
uuid <br> url <br> display | uuid <br> url <br> display <br> names <br> descriptions <br> sources <br> retired <br> dateCreated <br> lastUpdated <br> properties | uuid <br> url <br> display <br> names <br> descriptions <br> sources <br> retired <br> dateCreated <br> lastUpdated <br> properties <br> resourceVersion <br> auditInfo | name <br> description | name <br> description


### URIs
URL | Description | Response Code
--- | --- | ---
`GET /rest/v1/class` | Get/search all active concept classes in all sources | OK / Success <br> Not Found
`GET /rest/v1/class?source={source}` | Get/search all active concept classes in the specified source | OK / Success <br> Not Found
`GET /rest/v1/class/{uuid}` | Fetch details of the specified concept class | OK / Success <br> Not Found
`POST /rest/v1/class` | Creates a new class to the CIEL dictionary stack. <br> The message must have a name as a minimum | OK / Success <br> Not Found <br> Duplicate
`PUT /rest/v1/class/{uuid}` | Update an existing class | OK / Success <br> Not Found
`DELETE /rest/v1/class/{uuid}?!purge`  | Retire/void a class specified by the uuid | OK / Success <br> Not Found
`DELETE /rest/v1/class/{uuid}?purge`  | Delete a class specified by the uuid | OK / Success <br> Not Found

### Output Samples
```
{
  "class": [
    {
      "uuid" : "ASDSSFSFEFrvgeqr34e34we",
      "url" : "http://api.openconceptlab.org/rest/v1/class/ASDSSFSFEFrvgeqr34e34we"
      "display" : "Test",
      "names": [
         { "name": "Test",
           "locale": "en"
           "preferred": "True"
         }
       ]
      "descriptions": [
         { "description": "Acquired during patient encounter",
           "locale" "en",
           "preferred": "True"
         }
      ]
      "sources": [
        "ciel",
        "pih",
        "ampath",
        "snomed",
        "loinc",
      ],
      "retired" : "true",
      "dateCreated" : "2011-11-16T14:26:15Z",
      "lastUpdated" : "2011-11-16T14:26:15Z",
      "properties": [
         "hl7Code": "9393",
         "link": "http://www.loinc.org"
       ]
     }
   ]
}
```
The API exposes a representation of a source. Sources include both dictionaries and reference terminologies.

**URI:** ` rest/v1/source `

Example uses:
* ` GET rest/v1/source/ciel` - Get the CIEL dictionary source
* ` GET rest/v1/source/loinc ` - Get the LOINC reference source
* ` GET rest/v1/source/imr ` - Get the WHO IMR reference source

### Core Properties
``` 
id
url
name
display
description
type [dictionary, reference]
version
lastUpdated
active
properties [e.g. omrsVersion, owner, hl7Code] 
```

### URIs 
URL | Description | Response Code
--- | --- | ---
`GET /rest/v1/source` | Get/search active sources | OK / Success <br> Not Found
`GET /rest/v1/source/{id}` | Fetch the specified source | OK / Success <br> Not Found
`POST /rest/v1/source` | Creates a new source <br> The message must have a name and type for the source at minimum | OK / Success <br> Not Found <br> Duplicate
`PUT /rest/v1/source/{id}` | Updates the source specified by the uuid | OK / Success <br> Not Found
`DELETE /rest/v1/source/{id}`  | Deletes the source specified by the uuid | OK / Success <br> Not Found

### Parameters
**FILTER**

One can filter the results returned by passing in the following parameters:

* **Type of source** e.g. <br> 
` GET /rest/v1/source/?type=dictionary`<br>
` GET /rest/v1/source/?type=reference`

* **activeStatus** : In cases of retired sources then you may want to display these sources by passing a FALSE value to the activestatus parameter as shown <br>
` GET /rest/v1/source/?activeStatus="false" `

* Updated since: return sources updated since a particular date expressed in ISO 8601 format<br>
`GET /rest/v1/source/?updatedSince=2011-11-16T00:00:00Z`

**SORTING**
Sort the results based on a single field <br>
* sortAsc - sort ascending <br>
* sortDesc - sort descending <br>
```
GET /rest/v1/source/?sortAsc={property1}
```

**PAGINATION** 
Limits the number of results to return (default=20)<br>
``` 
GET /rest/v1/source/?count=50
```

**PARTIAL RESPONSE**
* fields - limit the fields that are returned in the response <br>
```
GET rest/v1/source/?fields=id,name
```

### OUTPUT SAMPLES

Please review the [Source Sample](https://github.com/OpenConceptLab/oclapi/blob/master/samples/source.json) page for an updated JSON sample of the GET request:

```
{
  "sources": [
    {
      "id": "ciel",
      "url": "http://api.openconceptlab.org/rest/source/ciel",
      "name": "CIEL Concept Dictionary",
      "type": "dictionary",
      "version": "1.4.3",
      "lastUpdated": "2013-02-13",
      "active" : "true",
      "properties": {
        "omrsVersion": "1.9.2",
        "owner": "Columbia University International eHealth Laboratory"
      }
    },
    {
      "id": "pih",
      "url": "http://api.openconceptlab.org/rest/source/pih",
      "name": "PIH Concept Dictionary",
      "type": "dictionary",
      "version": "1.1.2",
      "lastUpdated": "2013-02-13",
      "active" : "true",
      "properties": {
        "omrsVersion": "1.9.2",
        "owner": "Partners In Health"
      }
    }
  ]
}
```
 
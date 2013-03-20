# SOURCE (TOP level API resource)
URI: ` rest/v1/source `
### Core Properties
``` 
Id
url
name
type
version
active
properties [omrsversion ,last updated , owner ] 
```

### URIs 
URL | Description | Error Code
--- | --- | ---
GET rest/v1/source | Shows all active concept sources in the system(Default Pages=100) | OK / Success <br> Not Found
PUT rest/v1/source/{uid} | Updates a component of an active source specified by the uid eg version | OK / Success <br> Not Found
DELETE rest/v1/source/{uid}  | Deletes a source specified by the uid | OK / Success <br> Not Found
POST rest/v1/source | Creates a new source to the MCL collection. <br> The message must have a name and type for the source as a minimum | OK / Success <br> Not Found <br> Duplicate

### Parameters
**FILTER**

One can filter the results returned by passing in the following parameters

* **Name of source** e.g. <br>
` GET rest/v1/source/loinc ` <br>
` GET rest/v1/source/ciel `

* **Type of source** e.g. <br> 
` GET rest/v1/source/?type=’dictionary’ ` or  This returns OPENMRS implementations of dictionaries <br>
` GET rest/v1/source/?type=’mapsource’ ` This returns reference terminologies obtained from Apelon namespaces

* **Version of source** you want  <br>
` GET rest/v1/source/?version=’1.2.0’ `  for an exact version of the dictionary <br> 
` GET rest/v1/source/?version=>’1.2.0’ `  will return all sources that are version 1.2.0 and greater (more recent) <br> 
` GET rest/v1/source/?version=<’1.2.0’ `  will return older versions of the dictionary <br> 

* **activeStatus** : In cases of retired sources then you may want to display these sources by passing a FALSE value to the activestatus parameter as shown <br>
` GET rest/v1/source/?activeStatus=”FALSE’ `

* To specify the  **last date of update** e.g. <br>
` GET rest/v1/source/?lastupdated>’12/12/2012’  ` Pass in a date parameter in the format of dd/mm/yyyy

**SORTING**
Sort the results based on a single field <br>
* sortAsc - sort ascending <br>
* sortDesc - sort descending <br>
` GET rest/v1/source/?sortAsc={property1} `

**COUNT** 
Limits the number of results to return <br>
` GET rest/v1/source/?count=20 `

**PARTIAL RESPONSE**
* fields - limit the fields that are returned in the response <br>
` GET rest/v1/source/?fields=id,name `

### OUTPUT SAMPLES

Please review the [Source Sample](https://github.com/OpenConceptLab/oclapi/blob/master/samples/source.json) page  for an updated JSON sample of the GET request

```
{
  "sources": [
    {
      "id": "ciel",
      "url": "http://api.openconceptlab.org/rest/source/ciel",
      "name": "CIEL Concept Dictionary",
      "type": "dictionary",
      "version": "1.1.2",
      "active" : "true",
      "properties": {
        "omrsVersion": "1.6.5",
        "lastUpdated": "2013-02-13",
        "owner": "Columbia University International eHealth Laboratory"
      }
    },
    {
      "id": "pih",
      "url": "http://api.openconceptlab.org/rest/source/pih",
      "name": "PIH Concept Dictionary",
      "type": "dictionary",
      "version": "1.1.2",
      "active" : "true",
      "properties": {
        "omrsVersion": "1.6.5",
        "lastUpdated": "2013-02-13",
        "owner": "Partners In Health"
      }
    },
    {
      "id": "ampath",
      "url": "http://api.openconceptlab.org/rest/source/ampath",
      "name": "AMPATH Concept Dictionary",
      "type": "dictionary",
      "version": "1.1.2",
      "active" : "true",
      "properties": {
        "omrsVersion": "1.6.5",
        "lastUpdated": "2013-02-13",
        "owner": "AMPATH"
      }
    },
    {
      "id": "loinc",
      "url": "http://api.openconceptlab.org/rest/source/loinc",
      "name": "LOINC",
      "type": "mapsource",
      "version": "1.1.2",
      "active" : "true",
      "properties": {
        "omrsVersion": "1.6.5",
        "lastUpdated": "2013-02-13",
        "owner": "Regenstrief Institute"
      }
    },
    {
      "id": "icd-10",
      "url": "http://api.openconceptlab.org/rest/source/icd-10",
      "name": "ICD-10",
      "type": "mapsource",
      "version": "1.1.2",
      "active" : "true",
      "properties": {
        "omrsVersion": "1.6.5",
        "lastUpdated": "2013-02-13",
        "owner": "World Health Organization"
      }
    },
    {
      "id": "snomed",
      "url": "http://api.openconceptlab.org/rest/source/snomed",
      "name": "SNOMED",
      "type": "mapsource",
      "version": "1.1.2",
      "active" : "true",
      "properties": {
        "omrsVersion": "1.6.5",
        "lastUpdated": "2013-02-13",
        "owner": "IHTSP"
      }
    },
    {
      "id": "rxnorm",
      "url": "http://api.openconceptlab.org/rest/source/rxnorm",
      "name": "RxNORM",
      "type": "mapsource",
      "version": "1.1.2",
      "active" : "true",
      "properties": {
        "omrsVersion": "1.6.5",
        "lastUpdated": "2013-02-13",
        "owner": "US National Library of Medicine"
      }
    }
  ]
}

```
 

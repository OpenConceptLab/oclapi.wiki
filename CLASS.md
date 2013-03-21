# CONCEPT CLASS
This object access the class of concepts in various sources 

**URI :** /rest/v1/class 

### Core Properties
```
id
uuid
name
description
retired
dateCreated
dictionaries - indicates which of the concept dictionaries the datatype is used in
```

### URIs
URL | Description | Error Code
--- | --- | ---
GET rest/v1/class | Shows all active concept classes in the various sources of concepts (Default Pages=100) | OK / Success <br> Not Found
GET rest/v1/class/ciel | Shows all active concept classes in CIEL or other identified source (Default Pages=100) | OK / Success <br> Not Found
GET rest/v1/class/ciel/uid | Shows all details of a concept identified by the uid in CIEL (Default Pages=100) | OK / Success <br> Not Found
PUT rest/v1/class/ciel/{uid} | Updates a class existing in the active source specified by the uid eg version | OK / Success <br> Not Found
DELETE rest/v1/class/ciel/{uid}?!purge  | Retire/Void a class specified by the uid | OK / Success <br> Not Found
DELETE rest/v1/class/ciel/{uid}?purge  | Delete a class specified by the uid | OK / Success <br> Not Found
POST rest/v1/class/ciel/ | Creates a new class to the CIEL dictionary stack. <br> The message must have a name as a minimum | OK / Success <br> Not Found <br> Duplicate

### Representations
GET ref | GET Default | GET full | POST create | POST update
--- | --- | --- | --- | --- |
uuid  <br> display <br> links | uuid <br> display <br> name <br> description <br> retired <br> links<br> resourceVersion | uuid <br> display <br> name <br> description <br> retired <br> links<br> resourceVersion <br> auditInfo | name <br> description | name <br> description

### Output Samples
```
{
  "class": [
    { "id" : "123",
      "uuid" : "ASDSSFSFEFrvgeqr34e34we",
      "url" : "http://api.openconceptlab.org/rest/class/ciel/123"
      "name" : "Test",
      "description" : "Acquired during patient encounter",
      "retired" : "FALSE",
      "dateCreated" : "12/12/2012" (dd/mm/yyyy),
      "lastUpdated" : "12/12/2012" (dd/mm/yyyy),
      "dictionaries": [  {
          "CIEL",
          "PIH",
          "AMPATH" }
         ],
      "properties": [ {
         "hl7Code": "9393",
         "link": "http://www.loinc.org"
        }]
     }

   ]
}

```
# CONCEPT DATATYPE
This object is a top level resource that allows access the datatypes of concepts in various sources 

**URI :** /rest/v1/datatype 

### Core Properties
```
id
uuid
url
name
description
retired
dateCreated
lastUpdated
abbreviations (eg HL7)
dictionaries - indicates which of the concept dictionaries the datatype is used in
```

### URIs
URL | Description | Error Code
--- | --- | ---
GET rest/v1/datatype | Shows all active concept datatypes in the various sources of concepts (Default Pages=100) | OK / Success <br> Not Found
GET rest/v1/datatype/ciel | Shows all active concept datatypes in CIEL or other identified source (Default Pages=100) | OK / Success <br> Not Found
GET rest/v1/datatype/ciel/uid | Shows all details of a datatype identified by the uid in CIEL (Default Pages=100) | OK / Success <br> Not Found
PUT rest/v1/datatype/ciel/{uid} | Updates a datatype existing in the active source specified by the uid eg version | OK / Success <br> Not Found
DELETE rest/v1/datatype/ciel/{uid}?!purge  | Retire/Void a datatype specified by the uid | OK / Success <br> Not Found
DELETE rest/v1/datatype/ciel/{uid}?purge  | Delete a datatype specified by the uid | OK / Success <br> Not Found
POST rest/v1/datatype/ciel/ | Creates a new datatype to the CIEL dictionary stack. <br> The message must have a name as a minimum | OK / Success <br> Not Found <br> Duplicate

### Representations
GET ref | GET Default | GET full | POST create | POST update
--- | --- | --- | --- | --- |
uuid  <br> display <br> links | uuid <br> display <br> name <br> description <br> retired <br> links<br> resourceVersion <br> hl7Abbreviation | uuid <br> display <br> name <br> description <br> retired <br> links<br> resourceVersion <br> auditInfo <br> hl7Abbreviation | name <br> description | name <br> description

### Output Samples
```
{
  "datatype": [
    { "id" : "123",
      "uuid" : "ASDSSFSFEFrvgeqr34e34we",
      "url" : "http://api.openconceptlab.org/rest/datatype/ciel/123"
      "name" : "Numeric",
      "description" : "Numeric value including integer or float value",
      "retired" : "FALSE",
      "dateCreated" : "12/12/2012" (dd/mm/yyyy),
      "lastUpdated" : "12/12/2012" (dd/mm/yyyy),
      "dictionaries": [  {
          "CIEL",
          "PIH",
          "AMPATH" }
         ],
      "properties": [ {
         "hl7Abrreviation": "NM",
         "link": "http://www.hl7.org"
        }]
     }

   ]
}

```
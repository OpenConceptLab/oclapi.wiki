# CONCEPT MAPTYPE
This object is a top level resource that allows access the map types of concepts in various sources 

**URI :** /rest/v1/maptype 

### Core Properties
```
id
uuid
url
name
description
retired
isHidden
dateCreated
lastUpdated
dictionaries - indicates which of the concept dictionaries the maptype is used in
```

### URIs
URL | Description | Error Code
--- | --- | ---
GET rest/v1/maptype | Shows all active concept maptypes in the various sources of concepts (Default Pages=100) | OK / Success <br> Not Found
GET rest/v1/maptype/ciel | Shows all active concept maptypes in CIEL or other identified source (Default Pages=100) | OK / Success <br> Not Found
GET rest/v1/maptype/ciel/uid | Shows all details of a maptypes identified by the uid in CIEL (Default Pages=100) | OK / Success <br> Not Found
PUT rest/v1/maptype/ciel/{uid} | Updates a datatype existing in the active source specified by the uid eg version | OK / Success <br> Not Found
DELETE rest/v1/maptype/ciel/{uid}?!purge  | Retire/Void a maptype specified by the uid | OK / Success <br> Not Found
DELETE rest/v1/maptype/ciel/{uid}?purge  | Delete a maptype specified by the uid | OK / Success <br> Not Found
POST rest/v1/maptype/ciel/ | Creates a new maptype to the CIEL dictionary stack. <br> The message must have a name as a minimum | OK / Success <br> Not Found <br> Duplicate


### Output Samples
```
{
  "maptype": [
    { "id" : "123",
      "uuid" : "ASDSSFSFEFrvgeqr34e34we",
      "url" : "http://api.openconceptlab.org/rest/maptype/ciel/123"
      "name" : "SAME-AS",
      "description" : " ",
      "retired" : "FALSE",
      "dateCreated" : "12/12/2012" (dd/mm/yyyy),
      "lastUpdated" : "12/12/2012" (dd/mm/yyyy),
      "dictionaries": [  {
          "CIEL",
          "PIH",
          "AMPATH" }
         ],
     }

   ]
}

```
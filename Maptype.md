The API exposes a representation of map types. Map types are normalized across sources.

**URI :** `/rest/v1/maptype `

### Core Properties
```
uuid
url
display
names            # Synonyms, abbreviations, etc.
description
retired
isHidden
dateCreated
lastUpdated
sources            # Indicates sources in which mapType is used
```

### URIs
URL | Description | Response Code
--- | --- | ---
`GET /rest/v1/maptype` | Get/search active maptypes | OK / Success <br> Not Found
`GET /rest/v1/maptype/?source={source}` | Get/search maptypes in the specified source | OK / Success <br> Not Found
`GET /rest/v1/maptype/{uuid}` | Fetch the specified maptype | OK / Success <br> Not Found
`POST /rest/v1/maptype/ciel/` | Creates a new maptype <br> The message must have a name as a minimum | OK / Success <br> Not Found <br> Duplicate
`PUT /rest/v1/maptype/{uuid}` | Updates an existing maptype | OK / Success <br> Not Found
`DELETE /rest/v1/maptype/{uuid}?!purge` | Retire/Void a maptype specified by the uid | OK / Success <br> Not Found
`DELETE /rest/v1/maptype/{uuid}?purge` | Delete a maptype specified by the uid | OK / Success <br> Not Found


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
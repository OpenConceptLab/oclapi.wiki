Terminologies utilise various types of mappings eg SAME AS, NARROWER THAN etc. both interface and reference terminologies relate to each other using these mapping types. The API exposes a representation of map types. Map types are normalized across sources.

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
creator (uuid,display,url)
dateCreated
lastUpdated
dateChanged
sources            # Indicates sources in which mapType is used
resourceVersion
```

### Representations
GET ref | GET Default | GET full | POST create | POST update
--- | --- | --- | --- | --- |
uuid <br> url <br> display | uuid <br> url <br> display <br> names <br> descriptions <br> sources <br> retired <br> dateCreated <br> lastUpdated <br> retired <br> isHidden <br> dateChanged <br> sources <br> resourceVersion | uuid <br> url <br> display <br> names <br> descriptions <br> sources <br> retired <br> dateCreated <br> lastUpdated <br> retired <br> isHidden <br> dateChanged <br> sources <br> resourceVersion <br> creator | name <br> description | name <br> description

### URIs
URL | Description | Response Code
--- | --- | ---
`GET /rest/v1/maptype` | Get/search active maptypes | OK / Success <br> Not Found
`GET /rest/v1/maptype/?source={source}` | Get/search maptypes in the specified source | OK / Success <br> Not Found
`GET /rest/v1/maptype/{uuid}` | Fetch the specified maptype | OK / Success <br> Not Found
`POST /rest/v1/maptype/` | Creates a new maptype <br> The message must have a name as a minimum | OK / Success <br> Not Found <br> Duplicate
`PUT /rest/v1/maptype/{uuid}` | Updates an existing maptype | OK / Success <br> Not Found
`DELETE /rest/v1/maptype/{uuid}?!purge` | Retire/Void a maptype specified by the uid | OK / Success <br> Not Found
`DELETE /rest/v1/maptype/{uuid}?purge` | Delete a maptype specified by the uid | OK / Success <br> Not Found


### Output Samples
```
{
   "maptype": [
        {
            "uuid": "35543629-7d8c-11e1-909d-c80aa9edcf4e",
            "display": "SAME-AS",
            "name": "SAME-AS",
            "description": null,
            "isHidden": false,
            "retired": false,
            "sources": [
                 { "uuid" : "{uuid}",
                   "name" : "ciel" ,
                   "link" : "rest/v1/source/{cieluuid}"
                 }, 
                 { "uuid" : "{uuid}",
                   "name" : "pih" ,
                   "link" : "rest/v1/source/{pihuuid}"
                 }
             ],
            "auditInfo": {
                "creator": {
                    "uuid": "3c023ab8-82ff-11e2-96ef-f0def12f7061",
                    "display": "admin",
                    "links": [
                        {
                            "uri": "/rest/v1/user/3c023ab8-82ff-11e2-96ef-f0def12f7061",
                            "rel": "self"
                        }
                    ]
                },
                "dateCreated": "2013-03-02T00:00:00.000+0300",
                "changedBy": null,
                "dateChanged": null
            },
            "links": [
                {
                    "uri": "/rest/v1/maptype/35543629-7d8c-11e1-909d-c80aa9edcf4e",
                    "rel": "self"
                }
            ],
            "resourceVersion": "1.9"
        }
   ]
}

```
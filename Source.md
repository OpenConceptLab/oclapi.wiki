### Overview

The API exposes a representation of a `source` which can be a concept dictionary, reference terminologies, or indicator registry. Custom, user-generated dictionaries may also be supported. OCL aggregates several concept sources e.g from several OpenMRS (OMRS) implementations and several reference terminologies (like LOINC, ICD-10, SNOMED-CT). All these sources are local to the OCL server whereby OCL hosts OpenMRS dictionaries, additional custom dictionaries created by users, and reference terminologies such as SNOMED and ICD-10. Each of these are referred to as **source objects** and below is a proposed JSON representation. For reference terminologies, they are owned by specific persons/organisations that are not necessarily users and can be referred to as an authority. OCL will track the metadata of the various sources eg. when they change with internal versioning.

Regarding data modeling, we will have an OCL table that tracks all our sources(each source will have its own unique ID/uuid). This table will reference all other urls and links to complete details of the sources (like the internal server url) 

Example uses:
* ` GET rest/v1/source/ciel` - Get the CIEL dictionary source
* ` GET rest/v1/source/loinc ` - Get the LOINC reference source
* ` GET rest/v1/source/imr ` - Get the WHO IMR reference source

**URI:** ` rest/v1/source `

### Core Properties

``` 
id #refers to the unique id of the source in its home location eg the namespace id for ICD10 in LOINC
uuid
sourceId #refers to the unique id of the source as referenced by OCL
url #e.g."rest/v1/source/{id}"
names 
descriptions
abbreviation
type [dictionary or reference terminologies]
users #a user may subscribe to a source and these will be returned by this variable
retired
owner
     display
     contactName
     contactEmail
isEditable #not sure if this is required if we are using the API for internal OCL work, but if other users are sending requests to modify the source who is allowed to edit or not. eg SNOMED should not be editable
star 
comments
properties
    versionStatus #whether it is the source used in production or test
links
auditInfo
    creator       # username
    dateCreated   # datetime
    changedBy     # username
    dateChanged   # datetime
    dateReleased  # datetime
resourceVersion   #users may keep updating and changing their versions but OCL will track the specific user versions with an internal versioning number
```

### Representations
GET ref | GET Default | GET full | POST create | POST update
--- | --- | --- | --- | --- |
id <br> uuid <br> sourceId <br> url | id <br> uuid <br> sourceId <br> url <br> names  <br> descriptions <br>  abbreviation <br> type <br>  users <br>  retired <br> owner <br> isEditable <br> star <br> comments  <br> properties <br> links <br> resourceVersion | id <br> uuid <br> sourceId <br> url <br> names  <br> descriptions <br>  abbreviation <br> type <br>  users <br>  retired <br> owner <br> isEditable <br> star <br> comments  <br> properties <br> links <br> auditInfo <br> resourceVersion  | name <br> description <br> type | name <br> description <br> type

### URIs 
URL | Description | Response Code
--- | --- | ---
`GET /rest/v1/source` | Get/search active sources | OK / Success <br> Not Found
`GET /rest/v1/source/{uuid}` | Fetch the specified source identified by the uuid | OK / Success <br> Not Found
`GET /rest/v1/source?name='ciel' ` | Get/search sources by name where source name is ciel | OK / Success <br> Not Found
`POST /rest/v1/source` | Creates a new source <br> The message must have a name, description and type for the source at minimum | OK / Success <br> Not Found <br> Duplicate
`PUT /rest/v1/source/{uuid}` | Updates the source specified by the uuid | OK / Success <br> Not Found
`DELETE /rest/v1/source/{uuid}?purge`  | Deletes the source specified by the uuid | OK / Success <br> Not Found
`DELETE /rest/v1/source/{uuid}?!purge`  | Voids the source specified by the uuid. Active property will become False | OK / Success <br> Not Found

### Parameters

**FILTER** : One can filter the results returned by passing in the following parameters:

* **Type of source** e.g. <br> 
` GET /rest/v1/source/?type=dictionary`<br>
` GET /rest/v1/source/?type=reference`

* `activeStatus` : In cases of retired sources then you may want to display these sources by passing a FALSE value to the activestatus parameter as shown <br>
` GET /rest/v1/source/?activeStatus="false" `

* Updated since: return sources updated since a particular date expressed in ISO 8601 format<br>
`GET /rest/v1/source/?updatedSince=2011-11-16T00:00:00Z`


### OUTPUT SAMPLES

```
                "source": {
                    "id": 49747,
                    "uuid" : "8d492ee0-c2cc-11de-8d13-0010c6dffd0f",
                    "sourceId": 1158,
                    "url" : "http://www.openconceptlab.org/api/rest/v1/source/8d492ee0-c2cc-11de-8d13-0010c6dffd0f",
                "names": [
                     { "name": "Test",
                       "locale": "en",
                       "preferred": "True"
                     }
                 ],
                 "descriptions": [
                     { "description": "Acquired during patient encounter",
                       "locale" "en",
                       "preferred": "True"
                     }
                 ],                    
                "abbreviation": "CIEL",
                "type": "dictionary",   
                "users": [
                        {
                            "username": "judy" 
                        }
                    ],
                "retired" : "true",
                "owner": [
                        {
                            "display": "Columbia University International eHealth Laboratory" ,
                            "contactName": "Judy",  
                            "contactEmail": "judy@indiana.edu"                            
                        }
                    ],
                 "isEditable": false, #not sure if this is required if we are using the API for internal OCL work, but if other users are sending requests to modify the source who is allowed to edit or not. eg SNOMED should not be editable
                 "star" : [
			{
				"starCount": "4",
				"username": "judy1",
				"username": "judy2",
				"username": "judy3",
				"username": "judy4",
			}
		   ],
                  "comments" : [
                        { 
                                "username" : "john",
                                "comment" : "this is the best source i have ever seen"
                        }
                   ],
                  "properties": [
                        {
                           "versionStatus": "production"
                        }
                   ],
                  "links": [
                     {
                               "uri": "/rest/v1/source/8d492ee0-c2cc-11de-8d13-0010c6dffd0f",
                               "rel": "self"
                     }
                    ],                
                   "auditInfo": {
                               "creator": "admin",
                               "dateCreated": "2005-02-17T00:00:00.000+0300",
                               "changedBy": null,
                               "dateChanged": null,
                               "dateReleased": null
                     },
                   "resourceVersion": "0.9"

                }

```

### issues?

* Can users subscribe to a source?and if yes do they become members and what privileges come with such authority. we have use cases when the users adopt a dictionary for their use eg CIEL implementation, should they do so would their implementation be a new source or seen as users that subscribe to a specific source with certain privileges
* Due to the changes that occur in the various terminology and dictionary sources, i think version can be a subresource of source. the JSON data will be the same when a user calls /rest/v1/source/version/{gid}/ except updated for the different versions. Other ideas is to show all the versions for a source when this api is called, but common practice is that old versions should be retired(?valid assumption)
* We have Metrics of various terminologies. These may not be default representations but may be full representation. They are not clearly defined for the dictionaries and OCL would have to compute these, but are they important?. Would these be under properties of the source? Example of SNOMED metrics is shown

```
{
    "success": {
        "accessedResource": "/bioportal/ontologies/metrics/46896",
        "accessDate": "2013-04-13 01:00:39.203 PDT",
        "data": [
            {
                "ontologyMetricsBean": {
                    "id": 46896,
                    "numberOfAxioms": 0,
                    "numberOfClasses": 395036,
                    "numberOfIndividuals": 0,
                    "numberOfProperties": 41,
                    "maximumDepth": 32,
                    "maximumNumberOfSiblings": 20010,
                    "averageNumberOfSiblings": 1,
                    "classesWithOneSubclass": [
                        {
                            "string": [
                                10026001,
                                10035008,
                                10036009,
                                10042008,
                                10047002,
                                10048007,
                                9901000,
                                9907001,
                                9951005,
                                996007,
                                9970000,
                                997003,
                                9977002,
                                998008,
                                9984005,
                                9994000
                            ]
                        }
                    ],
                    "classesWithMoreThanXSubclasses": [
                        {
                            "entry": [
                                {
                                    "string": [
                                        91175000,
                                        30
                                    ]
                                },
                                {
                                    "string": [
                                        48537004,
                                        39
                                    ]
                                },
                                {
                                    "string": [
                                        49130001,
                                        30
                                    ]
                                },
                                {
                                    "string": [
                                        118856009,
                                        34
                                    ]
                                }
                            ]
                        }
                    ],
                    "classesWithNoDocumentation": [
                        {
                            "string": "limitpassed:394352"
                        }
                    ],
                    "classesWithNoAuthor": [
                        {
                            "string": "limitpassed:395036"
                        }
                    ],
                    "classesWithMoreThanOnePropertyValue": [
                        ""
                    ]
                }
            }
        ]
    }
}
```
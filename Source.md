### Overview

The API exposes a representation of a `source` which can be a concept dictionary (e.g. CIEL, AMPATH, PIH), reference terminology or codeset (e.g. SNOMED CT, ICD-10), or indicator registry (e.g. WHO Indicator Registry). Custom, user-generated dictionaries may also be supported. OCL aggregates several concept sources e.g from several OpenMRS (OMRS) implementations and several reference terminologies. Each of these are the source of concepts within OCL. For reference terminologies, they are owned by specific persons/organisations that are not necessarily users and can be referred to as an authority. OCL may track the metadata of the various sources with internal versioning.

For convenience and easy identification, sources may be referenced using a unique short-code (e.g. "loinc", "snomed", "icd10who") or the full UUID.

A `source` is read-only if its concepts are maintained externally to Open Concept Lab, such as CIEL or ICD-10. For a read-only source, only its metadata (e.g. description, owner, etc.) may be edited on OCL by a user with sufficient privileges. A writeable source is one that is being managed on OCL. Its metadata as well as concepts, classes, datatypes, mappings, maptypes, etc. may all be edited by a user with sufficient privileges.

The public's access to a `source` may be set to `Edit`, `View` or `None`. The concepts of a `source` marked as `Edit` or `View` may be searched and added to collections. A private source is one that is marked as `None`- only user's with explicitly shared access may search or perform actions on the concepts in a private source. In the future, more granular access control may be supported.

Example uses:
* ` GET rest/v1/source/ciel` - Get the CIEL dictionary source
* ` GET rest/v1/source/loinc ` - Get the LOINC reference source
* ` GET rest/v1/source/who-imr ` - Get the WHO IMR reference source

**URI:** `rest/v1/source`

### Core Properties

``` 
uuid
url
display
displayLocale
retired
properties
auditInfo
resourceVersion

shortCode           # e.g. ciel

names               # e.g. "CIEL", "Columbia University International eHealth Laboratory"
descriptions        # All descriptions for different locales
sourceType          # interface, reference, indicator registry, etc.
owner               # Username of the source owner
publicAccess        # "View", "Edit", "None"
sharedUsers         # List of usernames and access types
starCount           # Count of stars for this source
```

### Representations
GET ref | GET Default | GET full | POST create | POST update
--- | --- | --- | --- | --- |
id <br> uuid <br> sourceId <br> url | id <br> uuid <br> sourceId <br> url <br> names  <br> descriptions <br>  abbreviation <br> sourceType <br>  users <br>  retired <br> owner <br> isEditable <br> star <br> comments  <br> properties <br> links <br> resourceVersion | id <br> uuid <br> sourceId <br> url <br> names  <br> descriptions <br>  abbreviation <br> sourceType <br>  users <br>  retired <br> owner <br> isEditable <br> star <br> comments  <br> properties <br> links <br> auditInfo <br> resourceVersion  | name <br> description <br> sourceType | name <br> description <br> sourceType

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
` GET /rest/v1/source/?sourceType=dictionary`<br>
` GET /rest/v1/source/?sourceType=reference`

* `activeStatus` : In cases of retired sources then you may want to display these sources by passing a FALSE value to the activestatus parameter as shown <br>
` GET /rest/v1/source/?activeStatus="false" `

* Updated since: return sources updated since a particular date expressed in ISO 8601 format<br>
`GET /rest/v1/source/?updatedSince=2011-11-16T00:00:00Z`


### OUTPUT SAMPLES

```
{
    "__type__": "OclSource",

    "uuid" : "8d492ee0-c2cc-11de-8d13-0010c6dffd0f",
    "url" : "http://www.openconceptlab.org/api/rest/v1/source/8d492ee0-c2cc-11de-8d13-0010c6dffd0f",
    "display": "CIEL",
    "displayLocale": "en",
    "retired" : "true",
    "properties": {
        "versionStatus": "production"
    },
    "auditInfo": {
        "creator": "admin",
        "dateCreated": "2005-02-17T00:00:00.000+0300",
        "changedBy": null,
        "dateChanged": null,
        "dateReleased": null
    },
    "resourceVersion": "0.9",

    "shortCode": "ciel",
    "names": [
        {
            "name": "CIEL",
            "locale": "en",
            "nameType": "Short-Name",
            "preferred": true
        },
        {
            "name": "Columbia University International eHealth Laboratory",
            "locale": "en",
            "nameType": "Full-Name"
        }
    ],
    "descriptions": {},
    "sourceType": "dictionary",
    "owner": "paynejd",
    "publicAccess": "View",
    "sharedUsers": [],
    "starCount": "4"
}
```

### Issues

* Can users subscribe to a source? and if yes do they become members and what privileges come with such authority. we have use cases when the users adopt a dictionary for their use eg CIEL implementation, should they do so would their implementation be a new source or seen as users that subscribe to a specific source with certain privileges - JP: Yes! But not only to sources, but also to collections. This should happen similar to how it happens in GitHub. The info should be attached to the User resource, not the source/collection.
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
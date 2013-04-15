# OCL OBJECTS (JSON examples and Description)

This page describes in detail the technical elements of the OCL API and functionality. This is an initial draft and represents examples learnt from various players  in the  terminology business. Examples were derived from 
REST calls using 
* [BioOntology](http://www.bioontology.org/wiki/index.php/UMLS_REST_Services)
* OpenMRS
* Apelon API

### SOURCE
BioOntology exposes the collective UMLS resource of ontologies, which means that terminologies originate from several sources. This is the same idea of OCL which aggregates several concept sources eg from several OpenMRS(OMRS) implementations and several reference terminologies (through use of Apelon).An assumption is made that alll these sources are local to the OCL server (whereby OCL hosts all dictionaries and the apelon DTS service).This is referred to as **source** and below is a proposed JSON representation. For concept terminologies, they are owned by specific persons /organisations that are not necessarily users and can be referred to as an authority. OCL will track the metadata of the various sources eg when they change with an internal version id. 

```
"success": {
        "url": "rest/v1/source/{id}",  #is it better to represent the url using id or the name.Our default url suggestion for source is using the name eg /rest/v1/source/ciel  versus /rest/v1/source/1234 . I prefer the is since OCL can track globalID for all the terminology sources
        "accessDate": "2013-04-12 23:42:34.677 PDT", 
        "data": [
            {
                "source": {
                    "id": 49747,
                    "sourceId": 1158,
                    "internalVersionNumber": 16,  #users may keep updating and changing their versions but OCL will track the specific user versions with an internal versioning number
                    "userIds": [
                        {
                            "int": 39842 # ?do we need user ids and names or is referencing an authority enough
                        }
                    ],
                    "versionNumber": "1.0.0",
                    "versionStatus": "production",
                    "type": "dictionary",    #?we have 2 types, dictionary and reference terminologies. Do need others
                    "active" : "true",
                    "dateCreated": "2013-02-07 13:29:15.0 PST",
                    "dateReleased": "2013-02-07 00:00:00.0 PST",
                    "name": "CIEL Concept Dictionary",
                    "description": "The CIEL concept dictionary is adopted from the MVP and serves as the main curated source for OCl.",
                    "abbreviation": "CIEL",
                    "owner": "Columbia University International eHealth Laboratory",
                    "contactName": "Judy",  #?should this be separate or given as a url from the users object
                    "contactEmail": "judy@indiana.edu",
                    "isEditable": false, #not sure if this is required if we are using the API for internal OCL work, but if other users are sending requests to modify the source who is allowed to edit or not. eg SNOMED should not be editable
                }
            }
        ]
    }
}

```

**issues?** 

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

more on [LOINC metrics ](https://github.com/OpenConceptLab/oclapi/blob/master/samples/loincMetrics)

### CONCEPTS

OCL has worked hand in hand with the CIEL OpenMRS dictionary , which has become the defacto community standard for OMRS implementations worldwide. The dictionary can be considered as providing interface terminologies, that allow description of the concepts used to collect data in health facilities and in communities using desktops and mobile devices

OCL currently hosts 3 instances of OMRS (AMPATTH, MVP, PIH) whose resources are exposed using the OMRS rest service provided as a module by OMRS. OCL will concentrate on the interface terminologies, since the reference terminologies have well developed APIs available here 

* [RxNorm API](http://rxnav.nlm.nih.gov/RxNormAPI.html)
* [UMLS API](https://uts.nlm.nih.gov/home.html)
* [LexEVS API](https://gforge.nci.nih.gov/projects/lexevs)

Primary concept source for OCL is the CIEL dictionary. On calling  the  unique URI for concepts in a OCL, by default the following characteristics will be displayed



  
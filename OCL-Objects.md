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

```
{
   "uuid":"5959AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA",
   "id": "ciel_5959",   #do we need this when we already have the uuid?
   "display":"COUGH DURATION",  #refers to the default concept name for local locale
   "name":{
      "display":"COUGH DURATION",
      "uuid":"3101BBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBB",
      "name":"COUGH DURATION",
      "locale":"en",
      "localePreferred":false,
      "conceptNameType":"FULLY_SPECIFIED",
      "links":[
         {
            "uri":"/rest/v1/concept/5959AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA/name/3101BBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBB",
            "rel":"self" #format is rest/v1/concept/{conceptuuid}/conceptName/{conceptNameuuid}
         },
         {
            "uri":"/rest/v1/concept/5959AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA/name/3101BBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBB"?v=full",
            "rel":"full"
         }
      ],
      "resourceVersion":"1.9"
   },
   "datatype":{
      "uuid":"8d4a48b6-c2cc-11de-8d13-0010c6dffd0f",
      "display":"Coded",
      "links":[
         {
            "uri":"/rest/v1/datatype/8d4a48b6-c2cc-11de-8d13-0010c6dffd0f",
            "rel":"self"
         }
      ]
   },
   "conceptClass":{
      "uuid":"8d491e50-c2cc-11de-8d13-0010c6dffd0f",
      "display":"Question",
      "links":[
         {
            "uri":"/rest/v1/conceptclass/8d491e50-c2cc-11de-8d13-0010c6dffd0f",
            "rel":"self"
         }
      ]
   },
   "set":false,
   "version":"",
   "retired":false,
   "names":[   #point where we capture several locales
      {
         "uuid":"3101BBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBB",
         "display":"COUGH DURATION",
         "links":[
            {
               "uri":"/rest/v1/concept/5959AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA/name/3101BBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBB",
               "rel":"self"
            }
         ]
      }
   ],
   "descriptions":[
      {
         "uuid":"2588FFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFF",
         "display":"Question on encounter form, describes cough duration on review of systems.",
         "links":[
            {
               "uri":"/rest/v1/concept/5959AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA/description/2588FFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFF",
               "rel":"self"
            }
         ]
      }
   ],
   "mappings":[  #initial thoughts were mapping should be a subresource but this was moved to a top level resource. Of note is that we have direct and indirect mappings to represent here
      {
         "uuid":"137788ABBBBBBBBBBBBBBBBBBBBBBBBBBBBB",  
         "display":"SNOMED NP: 162442009",
         "links":[
            {
               "uri":"/rest/v1/maptype?conceptuuid=5959AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA", # ? is it better to pass in the uuid of the maptype or to pass in the concept id as a parameter as shown? Follow up with Jon on thoughts of this,..Default format in OMRS is /ws/rest/v1/concept/{conceptuuid}/mapping/{mappinguuid}
               "rel":"self"
            }
         ]
      },
      {
         "uuid":"141683ABBBBBBBBBBBBBBBBBBBBBBBBBBBBB",
         "display":"SNOMED MVP: 59591000105007",
         "links":[
            {
               "uri":"/rest/v1/maptype?conceptuuid=5959AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA",
               "rel":"self"
            }
         ]
      },
      {
         "uuid":"136108ABBBBBBBBBBBBBBBBBBBBBBBBBBBBB",
         "display":"AMPATH: 5959",
         "links":[
            {
               "uri":"/rest/v1/maptype?conceptuuid=5959AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA",
               "rel":"self"
            }
         ]
      }
   ],
   "answers":[
      {
         "uuid":"1072AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA",
         "display":"DAYS",
         "links":[
            {
               "uri":"/rest/v1/concept/1072AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA",  #in this case its a coded answer.. so the answer is basically the URI of the concept returned a s default. When full then the concept details of the  answer will be displayed
               "rel":"self"
            }
         ]
      },
      {
         "uuid":"1073AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA",
         "display":"WEEKS",
         "links":[
            {
               "uri":"/rest/v1/concept/1073AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA",
               "rel":"self"
            }
         ]
      },
      {
         "uuid":"1074AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA",
         "display":"MONTHS",
         "links":[
            {
               "uri":"/rest/v1/concept/1074AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA",
               "rel":"self"
            }
         ]
      }
   ],
   "setMembers":[

   ],
   "links":[
      {
         "uri":"/rest/v1/concept/5959AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA",
         "rel":"self"
      },
      {
         "uri":"/rest/v1/concept/5959AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA?v=full",
         "rel":"full"
      }
   ],
   "resourceVersion":"1.9"
}

```
Depending on the concept datatype, variations may be observed int the fields returned. For example the data in a numeric concept like weight will have additional parameters like weight etc as illustarted below. This example also demonstrates a **FULL representation**of making a REST call on the URI

```

{
    "uuid": "159428AAAAAAAAAAAAAAAAAAAAAAAAAAAAAA",
    "id": "ciel_159428",
    "display": "Weight percentile",
    "name": {
        "display": "Weight percentile",
        "uuid": "106514BBBBBBBBBBBBBBBBBBBBBBBBBBBBBB",
        "name": "Weight percentile",
        "locale": "en",
        "localePreferred": false,
        "conceptNameType": "FULLY_SPECIFIED",
        "links": [
            {
                "uri": "/rest/v1/concept/159428AAAAAAAAAAAAAAAAAAAAAAAAAAAAAA/name/106514BBBBBBBBBBBBBBBBBBBBBBBBBBBBBB",
                "rel": "self"
            },
            {
                "uri": "/rest/v1/concept/159428AAAAAAAAAAAAAAAAAAAAAAAAAAAAAA/name/106514BBBBBBBBBBBBBBBBBBBBBBBBBBBBBB?v=full",
                "rel": "full"
            }
        ],
        "resourceVersion": "1.9"
    },
    "datatype": {
        "uuid": "8d4a4488-c2cc-11de-8d13-0010c6dffd0f",
        "display": "Numeric",
        "name": "Numeric",
        "description": "Numeric value, including integer or float (e.g., creatinine, weight)",
        "hl7Abbreviation": "NM",
        "retired": false,
        "links": [
            {
                "uri": "/rest/v1/datatype/8d4a4488-c2cc-11de-8d13-0010c6dffd0f",
                "rel": "self"
            },
            {
                "uri": "/rest/v1/datatype/8d4a4488-c2cc-11de-8d13-0010c6dffd0f?v=full",
                "rel": "full"
            }
        ],
        "resourceVersion": "1.8"
    },
    "conceptClass": {
        "uuid": "8d491a9a-c2cc-11de-8d13-0010c6dffd0f",
        "display": "Finding",
        "name": "Finding",
        "description": "Practitioner observation/finding",
        "retired": false,
        "links": [
            {
                "uri": "/rest/v1/class/8d491a9a-c2cc-11de-8d13-0010c6dffd0f",
                "rel": "self"
            },
            {
                "uri": "/rest/v1/class/8d491a9a-c2cc-11de-8d13-0010c6dffd0f?v=full",
                "rel": "full"
            }
        ],
        "resourceVersion": "1.8"
    },
    "set": false,
    "version": "",
    "retired": false,
    "names": [
        {
            "display": "Weight percentile",
            "uuid": "106514BBBBBBBBBBBBBBBBBBBBBBBBBBBBBB",
            "name": "Weight percentile",
            "locale": "en",
            "localePreferred": false,
            "conceptNameType": "FULLY_SPECIFIED",
            "links": [
                {
                    "uri": "/rest/v1/concept/159428AAAAAAAAAAAAAAAAAAAAAAAAAAAAAA/name/106514BBBBBBBBBBBBBBBBBBBBBBBBBBBBBB",
                    "rel": "self"
                },
                {
                    "uri": "/rest/v1/concept/159428AAAAAAAAAAAAAAAAAAAAAAAAAAAAAA/name/106514BBBBBBBBBBBBBBBBBBBBBBBBBBBBBB?v=full",
                    "rel": "full"
                }
            ],
            "resourceVersion": "1.9"
        }
    ],
    "descriptions": [
        {
            "display": "Weight measured in terms of percentile to compare with the standard.",
            "uuid": "16060FFFFFFFFFFFFFFFFFFFFFFFFFFFFFFF",
            "description": "Weight measured in terms of percentile to compare with the standard.",
            "locale": "en",
            "links": [
                {
                    "uri": "/rest/v1/concept/159428AAAAAAAAAAAAAAAAAAAAAAAAAAAAAA/description/16060FFFFFFFFFFFFFFFFFFFFFFFFFFFFFFF",
                    "rel": "self"
                },
                {
                    "uri": "/rest/v1/concept/159428AAAAAAAAAAAAAAAAAAAAAAAAAAAAAA/description/16060FFFFFFFFFFFFFFFFFFFFFFFFFFFFFFF?v=full",
                    "rel": "full"
                }
            ],
            "resourceVersion": "1.9"
        }
    ],
    "mappings": [  #displays the term that the concept is mapped to , with details of the Mapping type.
        {
            "display": "SNOMED CT: 248353000",
            "uuid": "132880ABBBBBBBBBBBBBBBBBBBBBBBBBBBBB",
            "conceptReferenceTerm": {
                "uuid": "70a5bab9-1a39-35d5-b54e-fe2fe9ace872",
                "display": "SNOMED CT: 248353000",
                "links": [
                    {
                        "uri": "/rest/v1/mapping/70a5bab9-1a39-35d5-b54e-fe2fe9ace872", #in OMRS 1.9 this is referred to as conceptReferenceTerm
                        "rel": "self"
                    }
                ]
            },
            "conceptMapType": {
                "uuid": "35543629-7d8c-11e1-909d-c80aa9edcf4e",
                "display": "SAME-AS",
                "links": [
                    {
                        "uri": "/rest/v1/maptype/35543629-7d8c-11e1-909d-c80aa9edcf4e",
                        "rel": "self"
                    }
                ]
            },
            "links": [  #that show the mappings of a concept are ...TO DO ...refine these links for the specific concept
                {
                    "uri": "/rest/v1/mapping?conceptUuid=159428AAAAAAAAAAAAAAAAAAAAAAAAAAAAAA", #OMRS represents this as concept/{uuid}/mapping/{mappinguuid}
                    "rel": "self"
                },
                {
                    "uri": "/rest/v1/mapping?conceptUuid=159428AAAAAAAAAAAAAAAAAAAAAAAAAAAAAA&v=full",
                    "rel": "full"
                }
            ],
            "resourceVersion": "1.9"
        },
        {
            "display": "PIH: 2217",
            "uuid": "132841ABBBBBBBBBBBBBBBBBBBBBBBBBBBBB",
            "conceptReferenceTerm": {
                "uuid": "bd3f91f4-67f8-3770-b3fd-b189d7eddc63",
                "display": "PIH: 2217",
                "links": [
                    {
                        "uri": "/rest/v1/mapping/bd3f91f4-67f8-3770-b3fd-b189d7eddc63",
                        "rel": "self"
                    }
                ]
            },
            "conceptMapType": {
                "uuid": "35543629-7d8c-11e1-909d-c80aa9edcf4e",
                "display": "SAME-AS",
                "links": [
                    {
                        "uri": "/rest/v1/maptype/35543629-7d8c-11e1-909d-c80aa9edcf4e",
                        "rel": "self"
                    }
                ]
            },
            "links": [
                {
                    "uri": "/rest/v1/mapping?conceptUuid=159428AAAAAAAAAAAAAAAAAAAAAAAAAAAAAA",
                    "rel": "self"
                },
                {
                    "uri": "/rest/v1/mapping?conceptUuid=159428AAAAAAAAAAAAAAAAAAAAAAAAAAAAAA?v=full",
                    "rel": "full"
                }
            ],
            "resourceVersion": "1.9"
        }
    ],
    "answers": [],
    "setMembers": [],
    "auditInfo": {
        "creator": {
            "uuid": "3c023ab8-82ff-11e2-96ef-f0def12f7061",
            "display": "admin",
            "links": [
                {
                    "uri": "rest/v1/user/3c023ab8-82ff-11e2-96ef-f0def12f7061",
                    "rel": "self"
                }
            ]
        },
        "dateCreated": "2010-08-25T19:34:08.000+0300",
        "changedBy": {
            "uuid": "3c023ab8-82ff-11e2-96ef-f0def12f7061",
            "display": "admin",
            "links": [
                {
                    "uri": "/rest/v1/user/3c023ab8-82ff-11e2-96ef-f0def12f7061",
                    "rel": "self"
                }
            ]
        },
        "dateChanged": "2010-08-28T22:01:45.000+0300"
    },
    "hiNormal": null,
    "hiAbsolute": null,
    "hiCritical": null,
    "lowNormal": null,
    "lowAbsolute": null,
    "lowCritical": null,
    "units": "",
    "precise": false,
    "links": [
        {
            "uri": "/rest/v1/concept/159428AAAAAAAAAAAAAAAAAAAAAAAAAAAAAA",
            "rel": "self"
        }
    ],
    "resourceVersion": "1.9"

```

**ISSUES**

We have treated datatypes as a top level resource, that is sharable across various OCL sources.. eg from a  collection or a concept source. In the Apelon search and LOINC search, the data types are not specified. A typical concept search appears as below using Apelon

```
**Cough (finding)**

Code: F-24100
Id: 49727
Namespace: SNOMED CT ( 2006.01.6AA )

**Preferred Term**

Cough

**Synonyms**

Cough (finding)
Cough, NOS
Finding of cough
Finding of cough (finding)
Observation of cough
**Properties**
Code in Source		49727002
Concept Status		Current
NHS Clinical Terms Version 3		XE0qn
SNOMED Legacy-style Code		F-24100
SNOMED_ICD9_MAP		786.2
UMLS CUI		C0010200
UMLS Semantic Type		Sign or Symptom
subset		H

**Superconcepts**

Functional finding of respiratory tract (finding)

**Subconcepts**

Allergic cough (finding)
Barking cough (finding)
Bovine cough (finding)
Brassy cough (finding)
Chesty cough (finding)
Chronic cough (finding)
Clearing throat - hawking (finding)
Complaining of cough (finding)
Cough after eating (finding)
Cough at rest (finding)
Cough on exercise (finding)
Cough reflex present (finding)
Cough suppression (finding)
Cough when swallowing (finding)
Cough with fever (finding)
Coughing ineffective (finding)
Croupy cough (finding)
Decreased coughing (finding)
Dry cough (finding)
Early morning cough (finding)
Effective cough (finding)
Evening cough (finding)
Finding related to ability to cough (finding)
Hemoptysis (finding)
Increasing frequency of cough (finding)
Morning cough (finding)
Nocturnal cough (finding)
Non-productive cough (finding)
Paroxysmal cough (finding)
Persistent cough (finding)
Postural cough (finding)
Productive cough (finding)
Respiratory tract congestion and cough (disorder)
Smokers' cough (disorder)
Spasmodic cough (finding)
Tracheal esophageal fistula cough (finding)
Unexplained cough (finding)

**Roles**

some	Finding site (attribute)		Respiratory tract structure (body structure)

**Inverse Roles**

some	Associated finding (attribute)		No cough (context-dependent category)
some	Associated with (attribute)		Tussive syncope (disorder)

**Concept Associations**

none

**Inverse Concept Associations**

none

**Subsets**

none

```

Using the LOINC browser [here](http://search.loinc.org/) searching a concept returns the following result

```
NAME
Fully-Specified Name: 	
 	Component  	Property  	Time Aspect  	System  	Scale  	Method
        Reagin Ab 	ACnc 	           Pt 	          CSF 	         Ord 	VDRL

PART DEFINITION/DESCRIPTION(S)
 	Rapid Plasma Reagin (RPR) refers to a blood test that detects specific antibodies in the serum of patients infected with Treponema pallidum, the organim that causes syphilis. The term reagin means that this test does not look for antibodies against the actual bacterium, but rather for antibodies against substances released by cells when they are damaged by T. pallidum. Another test often used to screen for syphilis is the Venereal Disease Research Laboratory VDRL slide test, however, the RPR test is generally preferred due to its ease of use. In addition to screening for syphilis, an RPR level (also called a titer) can be used to track the progress of the disease over time and its response to therapy.
 	Copyright: Text is available under the Creative Commons Attribution/Share-Alike License. See http://creativecommons.org/licenses/by-sa/3.0/ for details.
 	Source: Wikipedia, URL: Reagin (Wikipedia)
 

BASIC ATTRIBUTES
 	Class/Type:	                MICRO/Lab
 	Common Lab Results Rank:	#1142
 	Common SI Lab Results Rank:	#1142
 	Last Updated:	                2008/08/21
 	Order vs. Obs.:	                Both
 	Status:	                        Active

```

Therefore, in the reference terminologies the datatypes are missing , and the concept classes are implied eg RxNorm will be of Drug, and LOINC is likely to be of the type Procedures,Tests. 

1. We need to decide if the datatypes can be generic that will include future expansions of OCL into collections, indicators etc

### Details of the Concept Class
Classes in OMRS group the interface concepts. The reference terminologies do not have explicit classes but actually have broad classifications (varies from terminology to another) Eg the ICD 9 tree will have the following branches (Missing in LOINC) 
```
     + DISEASES AND INJURIES [001-999.99]
     + PROCEDURES [00-99.99]
     + SUPPLEMENTARY CLASSIFICATION OF EXTERNAL CAUSES OF INJURY AND POISONING [E800-E999.9]
     + SUPPLEMENTARY CLASSIFICATION OF FACTORS INFLUENCING HEALTH STATUS AND CONTACT WITH HEALTH SERVICES [V01-V85.4]

```

The SNOMED CT tree has  a mixture of classes (Jon do we need to capture everything to populate the class resource?
```
- SNOMED CT Concept (SNOMED RT+CTV3)
     + Body structure (body structure)
     + Clinical finding (finding)
     + Context-dependent category (context-dependent category)
     + Environments and geographical locations (environment / location)
     + Event (event)
     + Linkage concept (linkage concept)
     + Observable entity (observable entity)
     + Organism (organism)
     + Pharmaceutical / biologic product (product)
     + Physical force (physical force)
     + Physical object (physical object)
     + Procedure (procedure)
     + Qualifier value (qualifier value)
     + Record artifact (record artifact)
     + Social context (social concept)
     + Special concept (special concept)
     + Specimen (specimen)
     + Staging and scales (staging scale)
     + Substance (substance)
```
In OMRS 1.9 a class of indicator is introduced but its not in use. Refer to ongoing discussion on designing the indicators on this ticket [Indicators](https://github.com/OpenConceptLab/oclapi/issues/11)

JSON representation of a class is as shown

```
{
    "uuid": "8d492ee0-c2cc-11de-8d13-0010c6dffd0f",
    "display": "Misc Order",
    "name": "Misc Order",
    "description": "Orderable items which aren't tests or drugs",
    "retired": false,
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
        "dateCreated": "2005-02-17T00:00:00.000+0300",
        "changedBy": null,
        "dateChanged": null
    },
    "links": [
        {
            "uri": "NEED-TO-CONFIGURE/ws/rest/v1/conceptclass/8d492ee0-c2cc-11de-8d13-0010c6dffd0f",
            "rel": "self"
        }
    ],
    "resourceVersion": "1.8"
}

``` 

**Issues**

If we use this approach for indicators then we need an additional JSON component to show the names and URIs of concepts that are indicators..(Judy thinks this is too complex for an issue like indicators)

### Details of the Concept Mappings

A sample mapping of a concept can be as shown below (Full rep). This has been designed to include the components of concepts returned by the reference terminology engines..

**To do**

* will we create relative links for the reference terms to further search from Apelon DTS??
*  Do we need to factor in copyright issues eg with SNOMED CT for our users?

```

{
    "display": "SNOMED CT: 248353000",
    "uuid": "132880ABBBBBBBBBBBBBBBBBBBBBBBBBBBBB",
    "conceptReferenceTerm": {
        "uuid": "70a5bab9-1a39-35d5-b54e-fe2fe9ace872",
        "display": "SNOMED CT: 248353000",
        "name": null,
        "synonyms":{
            "name": "cough",
        },
        "conceptSource": {
            "uuid": "1ADDDDDDDDDDDDDDDDDDDDDDDDDDDDDDDDDD",
            "display": "SNOMED CT",          
            "links": [
                {
                    "uri": "/rest/v1/source/1ADDDDDDDDDDDDDDDDDDDDDDDDDDDDDDDDDD",
                    "rel": "self"
                }
            ]
        },
        "code": "F-24100", #concept code within the source
        "description": null,
        "code": "248353000",
        "version": null,
        "retired": false,
        "superconcepts" : {
                "uuid": "79a5b239-1a39-35d5-b54e-fe2fe9ace872",
                "display": "SNOMED CT: 2483322300",
                "name": "Functional finding of resp sys",",
                "uri" : "[to decide on the link should be going back to Apelon servers]"
         },
        "subconcepts": {
                "uuid": "70a5b239-1a39-35d5-b54e-fe2fe9ace872",
                "display": "SNOMED CT: 248353000",
                "name": "Allergic cough",
                "uri" : "[to decide on the link should be going back to Apelon servers]"
         },
        "roles" : "allergic reaction",
        "inverse roles" : null,
        "links": [
            {
                "uri": "/rest/v1/conceptreferenceterm/70a5bab9-1a39-35d5-b54e-fe2fe9ace872", #? do we need to create a new top level resource that holds the reference terminologies within a dictionary. Rem this is a new feature for 1.9 OMRS.Thus the model would be this reference terminology, and an additional link to apelon DTS hosted by OCL (unless OCL services will search DTS on the fly and create dynamic links)
                "rel": "self"
            },
            {
                "uri": "/rest/v1/conceptreferenceterm/70a5bab9-1a39-35d5-b54e-fe2fe9ace872?v=full",
                "rel": "full"
            }
        ],
        "resourceVersion": "1.9"
    },
    "conceptMapType": {
        "uuid": "35543629-7d8c-11e1-909d-c80aa9edcf4e",
        "display": "SAME-AS",
        "name": "SAME-AS",
        "description": null,
        "isHidden": false,
        "retired": false,
        "inverseMappings" : null,  #are these similar to inverse associations eg CHILD OF...
        "links": [
            {
                "uri": "/rest/v1/maptype/35543629-7d8c-11e1-909d-c80aa9edcf4e",
                "rel": "self"
            },
            {
                "uri": "/ws/rest/v1/maptype/35543629-7d8c-11e1-909d-c80aa9edcf4e?v=full",
                "rel": "full"
            }
        ],
        "resourceVersion": "1.9"
    },
    "auditInfo": {
        "creator": {
            "uuid": "3c023ab8-82ff-11e2-96ef-f0def12f7061",
            "display": "admin",
            "links": [
                {
                    "uri": "/ws/rest/v1/user/3c023ab8-82ff-11e2-96ef-f0def12f7061",
                    "rel": "self"
                }
            ]
        },
        "dateCreated": "2010-08-28T22:01:45.000+0300"
    },
    "links": [
        {
            "uri": "/rest/v1/mapping?conceptuuid=159428AAAAAAAAAAAAAAAAAAAAAAAAAAAAAA",
            "rel": "self"
        }
    ],
    "resourceVersion": "1.9"
}

```

**Issues**
*  Is there a difference between concept associations and inverse concept associations

### COMMENTS and ANNOTATIONS

Users can add  comments a concept or a collection or  a source. The issue is at which data point will we store these comments and annotations(Jon will we create new tables to store these details?). Moreover curation and concept work tends to be in teams, hence we may want to support functionality(group functionality) of teams  like OCL core using concepts. the model should support comments/annotation history akin to github commit history. 

The concepts model should have several views
1. A user can see their total collection of comments made
2. one can view comments made on a concept/ source or collection by various users

Some examples of people with comments are here 
1. [Media](https://github.com/entwinemedia/annotations/wiki/Rest-comment)

JSON representation of comments is illustrated

```
{
 count: 4, // Result length
     {
         "uuid" : "bwhefw82-ur2usdmf-ndefwee"
         "conceptuuid": "1wqeqwe-asdd-asdad",
         "uri" : "  "
         "username": "judy",
         "comment": "...comment body..."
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

```
{
   "uuid":"5959AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA",
   "id": "ciel_5959",   #do we need this when we already have the uuid?
   "display":"COUGH DURATION",  #refers to the default concept name for local locale
   "name":{
      "display":"COUGH DURATION",
      "uuid":"3101BBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBB",
      "name":"COUGH DURATION",
      "locale":"en",
      "localePreferred":false,
      "conceptNameType":"FULLY_SPECIFIED",
      "links":[
         {
            "uri":"/rest/v1/concept/5959AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA/name/3101BBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBB",
            "rel":"self" #format is rest/v1/concept/{conceptuuid}/conceptName/{conceptNameuuid}
         },
         {
            "uri":"/rest/v1/concept/5959AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA/name/3101BBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBB"?v=full",
            "rel":"full"
         }
      ],
      "resourceVersion":"1.9"
   },
   "datatype":{
      "uuid":"8d4a48b6-c2cc-11de-8d13-0010c6dffd0f",
      "display":"Coded",
      "links":[
         {
            "uri":"/rest/v1/datatype/8d4a48b6-c2cc-11de-8d13-0010c6dffd0f",
            "rel":"self"
         }
      ]
   },
   "conceptClass":{
      "uuid":"8d491e50-c2cc-11de-8d13-0010c6dffd0f",
      "display":"Question",
      "links":[
         {
            "uri":"/rest/v1/conceptclass/8d491e50-c2cc-11de-8d13-0010c6dffd0f",
            "rel":"self"
         }
      ]
   },
   "set":false,
   "version":"",
   "retired":false,
   "names":[   #point where we capture several locales
      {
         "uuid":"3101BBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBB",
         "display":"COUGH DURATION",
         "links":[
            {
               "uri":"/rest/v1/concept/5959AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA/name/3101BBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBB",
               "rel":"self"
            }
         ]
      }
   ],
   "descriptions":[
      {
         "uuid":"2588FFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFF",
         "display":"Question on encounter form, describes cough duration on review of systems.",
         "links":[
            {
               "uri":"/rest/v1/concept/5959AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA/description/2588FFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFF",
               "rel":"self"
            }
         ]
      }
   ],
   "mappings":[  #initial thoughts were mapping should be a subresource but this was moved to a top level resource. Of note is that we have direct and indirect mappings to represent here
      {
         "uuid":"137788ABBBBBBBBBBBBBBBBBBBBBBBBBBBBB",  
         "display":"SNOMED NP: 162442009",
         "links":[
            {
               "uri":"/rest/v1/maptype?conceptuuid=5959AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA", # ? is it better to pass in the uuid of the maptype or to pass in the concept id as a parameter as shown? Follow up with Jon on thoughts of this,..Default format in OMRS is /ws/rest/v1/concept/{conceptuuid}/mapping/{mappinguuid}
               "rel":"self"
            }
         ]
      },
      {
         "uuid":"141683ABBBBBBBBBBBBBBBBBBBBBBBBBBBBB",
         "display":"SNOMED MVP: 59591000105007",
         "links":[
            {
               "uri":"/rest/v1/maptype?conceptuuid=5959AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA",
               "rel":"self"
            }
         ]
      },
      {
         "uuid":"136108ABBBBBBBBBBBBBBBBBBBBBBBBBBBBB",
         "display":"AMPATH: 5959",
         "links":[
            {
               "uri":"/rest/v1/maptype?conceptuuid=5959AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA",
               "rel":"self"
            }
         ]
      }
   ],
   "answers":[
      {
         "uuid":"1072AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA",
         "display":"DAYS",
         "links":[
            {
               "uri":"/rest/v1/concept/1072AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA",  #in this case its a coded answer.. so the answer is basically the URI of the concept returned a s default. When full then the concept details of the  answer will be displayed
               "rel":"self"
            }
         ]
      },
      {
         "uuid":"1073AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA",
         "display":"WEEKS",
         "links":[
            {
               "uri":"/rest/v1/concept/1073AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA",
               "rel":"self"
            }
         ]
      },
      {
         "uuid":"1074AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA",
         "display":"MONTHS",
         "links":[
            {
               "uri":"/rest/v1/concept/1074AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA",
               "rel":"self"
            }
         ]
      }
   ],
   "setMembers":[

   ],
   "links":[
      {
         "uri":"/rest/v1/concept/5959AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA",
         "rel":"self"
      },
      {
         "uri":"/rest/v1/concept/5959AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA?v=full",
         "rel":"full"
      }
   ],
   "resourceVersion":"1.9"
}

```
Depending on the concept datatype, variations may be observed int the fields returned. For example the data in a numeric concept like weight will have additional parameters like weight etc as illustarted below. This example also demonstrates a **FULL representation**of making a REST call on the URI

```

{
    "uuid": "159428AAAAAAAAAAAAAAAAAAAAAAAAAAAAAA",
    "id": "ciel_159428",
    "display": "Weight percentile",
    "name": {
        "display": "Weight percentile",
        "uuid": "106514BBBBBBBBBBBBBBBBBBBBBBBBBBBBBB",
        "name": "Weight percentile",
        "locale": "en",
        "localePreferred": false,
        "conceptNameType": "FULLY_SPECIFIED",
        "links": [
            {
                "uri": "/rest/v1/concept/159428AAAAAAAAAAAAAAAAAAAAAAAAAAAAAA/name/106514BBBBBBBBBBBBBBBBBBBBBBBBBBBBBB",
                "rel": "self"
            },
            {
                "uri": "/rest/v1/concept/159428AAAAAAAAAAAAAAAAAAAAAAAAAAAAAA/name/106514BBBBBBBBBBBBBBBBBBBBBBBBBBBBBB?v=full",
                "rel": "full"
            }
        ],
        "resourceVersion": "1.9"
    },
    "datatype": {
        "uuid": "8d4a4488-c2cc-11de-8d13-0010c6dffd0f",
        "display": "Numeric",
        "name": "Numeric",
        "description": "Numeric value, including integer or float (e.g., creatinine, weight)",
        "hl7Abbreviation": "NM",
        "retired": false,
        "links": [
            {
                "uri": "/rest/v1/datatype/8d4a4488-c2cc-11de-8d13-0010c6dffd0f",
                "rel": "self"
            },
            {
                "uri": "/rest/v1/datatype/8d4a4488-c2cc-11de-8d13-0010c6dffd0f?v=full",
                "rel": "full"
            }
        ],
        "resourceVersion": "1.8"
    },
    "conceptClass": {
        "uuid": "8d491a9a-c2cc-11de-8d13-0010c6dffd0f",
        "display": "Finding",
        "name": "Finding",
        "description": "Practitioner observation/finding",
        "retired": false,
        "links": [
            {
                "uri": "/rest/v1/class/8d491a9a-c2cc-11de-8d13-0010c6dffd0f",
                "rel": "self"
            },
            {
                "uri": "/rest/v1/class/8d491a9a-c2cc-11de-8d13-0010c6dffd0f?v=full",
                "rel": "full"
            }
        ],
        "resourceVersion": "1.8"
    },
    "set": false,
    "version": "",
    "retired": false,
    "names": [
        {
            "display": "Weight percentile",
            "uuid": "106514BBBBBBBBBBBBBBBBBBBBBBBBBBBBBB",
            "name": "Weight percentile",
            "locale": "en",
            "localePreferred": false,
            "conceptNameType": "FULLY_SPECIFIED",
            "links": [
                {
                    "uri": "/rest/v1/concept/159428AAAAAAAAAAAAAAAAAAAAAAAAAAAAAA/name/106514BBBBBBBBBBBBBBBBBBBBBBBBBBBBBB",
                    "rel": "self"
                },
                {
                    "uri": "/rest/v1/concept/159428AAAAAAAAAAAAAAAAAAAAAAAAAAAAAA/name/106514BBBBBBBBBBBBBBBBBBBBBBBBBBBBBB?v=full",
                    "rel": "full"
                }
            ],
            "resourceVersion": "1.9"
        }
    ],
    "descriptions": [
        {
            "display": "Weight measured in terms of percentile to compare with the standard.",
            "uuid": "16060FFFFFFFFFFFFFFFFFFFFFFFFFFFFFFF",
            "description": "Weight measured in terms of percentile to compare with the standard.",
            "locale": "en",
            "links": [
                {
                    "uri": "/rest/v1/concept/159428AAAAAAAAAAAAAAAAAAAAAAAAAAAAAA/description/16060FFFFFFFFFFFFFFFFFFFFFFFFFFFFFFF",
                    "rel": "self"
                },
                {
                    "uri": "/rest/v1/concept/159428AAAAAAAAAAAAAAAAAAAAAAAAAAAAAA/description/16060FFFFFFFFFFFFFFFFFFFFFFFFFFFFFFF?v=full",
                    "rel": "full"
                }
            ],
            "resourceVersion": "1.9"
        }
    ],
    "mappings": [  #displays the term that the concept is mapped to , with details of the Mapping type.
        {
            "display": "SNOMED CT: 248353000",
            "uuid": "132880ABBBBBBBBBBBBBBBBBBBBBBBBBBBBB",
            "conceptReferenceTerm": {
                "uuid": "70a5bab9-1a39-35d5-b54e-fe2fe9ace872",
                "display": "SNOMED CT: 248353000",
                "links": [
                    {
                        "uri": "/rest/v1/mapping/70a5bab9-1a39-35d5-b54e-fe2fe9ace872", #in OMRS 1.9 this is referred to as conceptReferenceTerm
                        "rel": "self"
                    }
                ]
            },
            "conceptMapType": {
                "uuid": "35543629-7d8c-11e1-909d-c80aa9edcf4e",
                "display": "SAME-AS",
                "links": [
                    {
                        "uri": "/rest/v1/maptype/35543629-7d8c-11e1-909d-c80aa9edcf4e",
                        "rel": "self"
                    }
                ]
            },
            "links": [  #that show the mappings of a concept are ...TO DO ...refine these links for the specific concept
                {
                    "uri": "/rest/v1/mapping?conceptUuid=159428AAAAAAAAAAAAAAAAAAAAAAAAAAAAAA", #OMRS represents this as concept/{uuid}/mapping/{mappinguuid}
                    "rel": "self"
                },
                {
                    "uri": "/rest/v1/mapping?conceptUuid=159428AAAAAAAAAAAAAAAAAAAAAAAAAAAAAA&v=full",
                    "rel": "full"
                }
            ],
            "resourceVersion": "1.9"
        },
        {
            "display": "PIH: 2217",
            "uuid": "132841ABBBBBBBBBBBBBBBBBBBBBBBBBBBBB",
            "conceptReferenceTerm": {
                "uuid": "bd3f91f4-67f8-3770-b3fd-b189d7eddc63",
                "display": "PIH: 2217",
                "links": [
                    {
                        "uri": "/rest/v1/mapping/bd3f91f4-67f8-3770-b3fd-b189d7eddc63",
                        "rel": "self"
                    }
                ]
            },
            "conceptMapType": {
                "uuid": "35543629-7d8c-11e1-909d-c80aa9edcf4e",
                "display": "SAME-AS",
                "links": [
                    {
                        "uri": "/rest/v1/maptype/35543629-7d8c-11e1-909d-c80aa9edcf4e",
                        "rel": "self"
                    }
                ]
            },
            "links": [
                {
                    "uri": "/rest/v1/mapping?conceptUuid=159428AAAAAAAAAAAAAAAAAAAAAAAAAAAAAA",
                    "rel": "self"
                },
                {
                    "uri": "/rest/v1/mapping?conceptUuid=159428AAAAAAAAAAAAAAAAAAAAAAAAAAAAAA?v=full",
                    "rel": "full"
                }
            ],
            "resourceVersion": "1.9"
        }
    ],
    "answers": [],
    "setMembers": [],
    "auditInfo": {
        "creator": {
            "uuid": "3c023ab8-82ff-11e2-96ef-f0def12f7061",
            "display": "admin",
            "links": [
                {
                    "uri": "rest/v1/user/3c023ab8-82ff-11e2-96ef-f0def12f7061",
                    "rel": "self"
                }
            ]
        },
        "dateCreated": "2010-08-25T19:34:08.000+0300",
        "changedBy": {
            "uuid": "3c023ab8-82ff-11e2-96ef-f0def12f7061",
            "display": "admin",
            "links": [
                {
                    "uri": "/rest/v1/user/3c023ab8-82ff-11e2-96ef-f0def12f7061",
                    "rel": "self"
                }
            ]
        },
        "dateChanged": "2010-08-28T22:01:45.000+0300"
    },
    "hiNormal": null,
    "hiAbsolute": null,
    "hiCritical": null,
    "lowNormal": null,
    "lowAbsolute": null,
    "lowCritical": null,
    "units": "",
    "precise": false,
    "links": [
        {
            "uri": "/rest/v1/concept/159428AAAAAAAAAAAAAAAAAAAAAAAAAAAAAA",
            "rel": "self"
        }
    ],
    "resourceVersion": "1.9"

```

ISSUES
We have treated datatypes as a top level resource, that is sharable across various OCL sources.. eg from a  collection or a concept source. In the Apelon search and LOINC search, the data types are not specified. A typical concept search appears as below using Apelon

```
**Cough (finding)**
Code: F-24100
Id: 49727
Namespace: SNOMED CT ( 2006.01.6AA )
**Preferred Term**
Cough
**Synonyms**
Cough (finding)
Cough, NOS
Finding of cough
Finding of cough (finding)
Observation of cough
**Properties**
Code in Source		49727002
Concept Status		Current
NHS Clinical Terms Version 3		XE0qn
SNOMED Legacy-style Code		F-24100
SNOMED_ICD9_MAP		786.2
UMLS CUI		C0010200
UMLS Semantic Type		Sign or Symptom
subset		H
**Superconcepts**
Functional finding of respiratory tract (finding)
**Subconcepts**
Allergic cough (finding)
Barking cough (finding)
Bovine cough (finding)
Brassy cough (finding)
Chesty cough (finding)
Chronic cough (finding)
Clearing throat - hawking (finding)
Complaining of cough (finding)
Cough after eating (finding)
Cough at rest (finding)
Cough on exercise (finding)
Cough reflex present (finding)
Cough suppression (finding)
Cough when swallowing (finding)
Cough with fever (finding)
Coughing ineffective (finding)
Croupy cough (finding)
Decreased coughing (finding)
Dry cough (finding)
Early morning cough (finding)
Effective cough (finding)
Evening cough (finding)
Finding related to ability to cough (finding)
Hemoptysis (finding)
Increasing frequency of cough (finding)
Morning cough (finding)
Nocturnal cough (finding)
Non-productive cough (finding)
Paroxysmal cough (finding)
Persistent cough (finding)
Postural cough (finding)
Productive cough (finding)
Respiratory tract congestion and cough (disorder)
Smokers' cough (disorder)
Spasmodic cough (finding)
Tracheal esophageal fistula cough (finding)
Unexplained cough (finding)
**Roles**
some	Finding site (attribute)		Respiratory tract structure (body structure)
**Inverse Roles**
some	Associated finding (attribute)		No cough (context-dependent category)
some	Associated with (attribute)		Tussive syncope (disorder)
**Concept Associations**
none
**Inverse Concept Associations**
none
**Subsets**
none

```

Using the LOINC browser [here](http://search.loinc.org/) searching a concept returns the following result

```
NAME
Fully-Specified Name: 	
 	Component  	Property  	Time Aspect  	System  	Scale  	Method
        Reagin Ab 	ACnc 	           Pt 	          CSF 	         Ord 	VDRL

PART DEFINITION/DESCRIPTION(S)
 	Rapid Plasma Reagin (RPR) refers to a blood test that detects specific antibodies in the serum of patients infected with Treponema pallidum, the organim that causes syphilis. The term reagin means that this test does not look for antibodies against the actual bacterium, but rather for antibodies against substances released by cells when they are damaged by T. pallidum. Another test often used to screen for syphilis is the Venereal Disease Research Laboratory VDRL slide test, however, the RPR test is generally preferred due to its ease of use. In addition to screening for syphilis, an RPR level (also called a titer) can be used to track the progress of the disease over time and its response to therapy.
 	Copyright: Text is available under the Creative Commons Attribution/Share-Alike License. See http://creativecommons.org/licenses/by-sa/3.0/ for details.
 	Source: Wikipedia, URL: Reagin (Wikipedia)
 

BASIC ATTRIBUTES
 	Class/Type:	                MICRO/Lab
 	Common Lab Results Rank:	#1142
 	Common SI Lab Results Rank:	#1142
 	Last Updated:	                2008/08/21
 	Order vs. Obs.:	                Both
 	Status:	                        Active

```

therefore the datatypes are missing , and the concept classes are implied eg RxNorm will be of Drug, and LOINC is likely to be of the type Procedures,Tests. 
1. We need to decide if the datatypes can be generic that will include future expansions of OCL into collections, indicators etc

### Details of the Concept Class
Classes in OMRS group the interface concepts. The reference terminologies do not have explicit classes but actually have broad classifications (varies from terminology to another) Eg the ICD 9 tree will have the following branches (Missing in LOINC) 

```
     + DISEASES AND INJURIES [001-999.99]
     + PROCEDURES [00-99.99]
     + SUPPLEMENTARY CLASSIFICATION OF EXTERNAL CAUSES OF INJURY AND POISONING [E800-E999.9]
     + SUPPLEMENTARY CLASSIFICATION OF FACTORS INFLUENCING HEALTH STATUS AND CONTACT WITH HEALTH SERVICES [V01-V85.4]

```

The SNOMED CT tree has  a mixture of classes (Jon do we need to capture everything to populate the class resource?

```
- SNOMED CT Concept (SNOMED RT+CTV3)
     + Body structure (body structure)
     + Clinical finding (finding)
     + Context-dependent category (context-dependent category)
     + Environments and geographical locations (environment / location)
     + Event (event)
     + Linkage concept (linkage concept)
     + Observable entity (observable entity)
     + Organism (organism)
     + Pharmaceutical / biologic product (product)
     + Physical force (physical force)
     + Physical object (physical object)
     + Procedure (procedure)
     + Qualifier value (qualifier value)
     + Record artifact (record artifact)
     + Social context (social concept)
     + Special concept (special concept)
     + Specimen (specimen)
     + Staging and scales (staging scale)
     + Substance (substance)
```

In OMRS 1.9 a class of indicator is introduced but its not in use. Refer to ongoing discussion on designing the indicators on this ticket [Indicators](https://github.com/OpenConceptLab/oclapi/issues/11)

JSON representation of a class is as shown below

```
{
    "uuid": "8d492ee0-c2cc-11de-8d13-0010c6dffd0f",
    "display": "Misc Order",
    "name": "Misc Order",
    "description": "Orderable items which aren't tests or drugs",
    "retired": false,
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
        "dateCreated": "2005-02-17T00:00:00.000+0300",
        "changedBy": null,
        "dateChanged": null
    },
    "links": [
        {
            "uri": "NEED-TO-CONFIGURE/ws/rest/v1/conceptclass/8d492ee0-c2cc-11de-8d13-0010c6dffd0f",
            "rel": "self"
        }
    ],
    "resourceVersion": "1.8"
}

``` 

**Issues**
If we use this approach for indicators then we need an additional JSON component to show the names and URIs of concepts that are indicators..(Judy thinks this is too complex for an issue like indicators)

### Details of the Concept Mappings

A sample mapping of a concept can be as shown below (Full rep). This has been designed to include the components of concepts returned by the reference terminology engines..

**To do**
* will we create relative links for the reference terms to further search from Apelon DTS??
* Do we need to factor in copyright issues eg with SNOMED CT for our users?


{
    "display": "SNOMED CT: 248353000",
    "uuid": "132880ABBBBBBBBBBBBBBBBBBBBBBBBBBBBB",
    "conceptReferenceTerm": {
        "uuid": "70a5bab9-1a39-35d5-b54e-fe2fe9ace872",
        "display": "SNOMED CT: 248353000",
        "name": null,
        "synonyms":{
            "name": "cough",
        },
        "conceptSource": {
            "uuid": "1ADDDDDDDDDDDDDDDDDDDDDDDDDDDDDDDDDD",
            "display": "SNOMED CT",          
            "links": [
                {
                    "uri": "/rest/v1/source/1ADDDDDDDDDDDDDDDDDDDDDDDDDDDDDDDDDD",
                    "rel": "self"
                }
            ]
        },
        "code": "F-24100", #concept code within the source
        "description": null,
        "code": "248353000",
        "version": null,
        "retired": false,
        "superconcepts" : {
                "uuid": "79a5b239-1a39-35d5-b54e-fe2fe9ace872",
                "display": "SNOMED CT: 2483322300",
                "name": "Functional finding of resp sys",",
                "uri" : "[to decide on the link should be going back to Apelon servers]"
         },
        "subconcepts": {
                "uuid": "70a5b239-1a39-35d5-b54e-fe2fe9ace872",
                "display": "SNOMED CT: 248353000",
                "name": "Allergic cough",
                "uri" : "[to decide on the link should be going back to Apelon servers]"
         },
        "roles" : "allergic reaction",
        "inverse roles" : null,
        "links": [
            {
                "uri": "/rest/v1/conceptreferenceterm/70a5bab9-1a39-35d5-b54e-fe2fe9ace872", #? do we need to create a new top level resource that holds the reference terminologies within a dictionary. Rem this is a new feature for 1.9 OMRS.Thus the model would be this reference terminology, and an additional link to apelon DTS hosted by OCL (unless OCL services will search DTS on the fly and create dynamic links)
                "rel": "self"
            },
            {
                "uri": "/rest/v1/conceptreferenceterm/70a5bab9-1a39-35d5-b54e-fe2fe9ace872?v=full",
                "rel": "full"
            }
        ],
        "resourceVersion": "1.9"
    },
    "conceptMapType": {
        "uuid": "35543629-7d8c-11e1-909d-c80aa9edcf4e",
        "display": "SAME-AS",
        "name": "SAME-AS",
        "description": null,
        "isHidden": false,
        "retired": false,
        "inverseMappings" : null,  #are these similar to inverse associations eg CHILD OF...
        "links": [
            {
                "uri": "/rest/v1/maptype/35543629-7d8c-11e1-909d-c80aa9edcf4e",
                "rel": "self"
            },
            {
                "uri": "/rest/v1/maptype/35543629-7d8c-11e1-909d-c80aa9edcf4e?v=full",
                "rel": "full"
            }
        ],
        "resourceVersion": "1.9"
    },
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
        "dateCreated": "2010-08-28T22:01:45.000+0300"
    },
    "links": [
        {
            "uri": "/rest/v1/mapping?conceptuuid=159428AAAAAAAAAAAAAAAAAAAAAAAAAAAAAA",
            "rel": "self"
        }
    ],
    "resourceVersion": "1.9"
}

**Issues**

*  Is there a difference between concept associations and inverse concept associations

### COMMENTS and ANNOTATIONS

Users can add  comments a concept or a collection or  a source. The issue is at which data point will we store these comments and annotations(Jon will we create new tables to store these details?). Moreover curation and concept work tends to be in teams, hence we may want to support functionality(group functionality) of teams  like OCL core using concepts. the model should support comments/annotation history akin to github commit history. 

The concepts model should have several views
1. A user can see their total collection of comments made
2. one can view comments made on a concept/ source or collection by various users

Some examples of people with comments are here 
1. [Media](https://github.com/entwinemedia/annotations/wiki/Rest-comment)

JSON representation of comments is illustrated

```
{
 count: 4, // Result length
     {
         "uuid" : "bwhefw82-ur2usdmf-n
         "conceptid": {conceptid},
         "uri"
         "username": {username},
         "comment": "...comment body..."
      }
}
```

**Issues**
*  do we want to support anonymous comments?
*  due to multiple users... will we support different locales? like Kiwashili and English 
*  do we envision that a user may want to keep a comment private (only for self) and will we allow that?




  
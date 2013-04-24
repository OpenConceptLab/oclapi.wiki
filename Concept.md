OCL has developed in part to provide greater access and functionality to the Columbia International eHealth Laboratory (CIEL) OpenMRS dictionary, which has become the defacto community standard for OMRS implementations worldwide. The dictionary provides interface terminologies, that allow description of the concepts used to collect data in health facilities and in communities using desktops and mobile devices

OCL currently hosts 3 OpenMRS dictionaries: CIEL, AMPATH, and PIH. Each of these source objects are exposed using the OMRS rest service provided as a module by OMRS. 

OCL will concentrate on the interface terminologies, since the reference terminologies have well developed APIs available here:

* [RxNorm API](http://rxnav.nlm.nih.gov/RxNormAPI.html)
* [UMLS API](https://uts.nlm.nih.gov/home.html)
* [LexEVS API](https://gforge.nci.nih.gov/projects/lexevs)

Primary concept source for OCL is the CIEL dictionary. The API exposes a representation of a concept. 

**URI:** `/rest/v1/concept` 

Example uses:
* `GET /rest/v1/concept?q=malaria` - search concepts for malaria
* `GET /rest/v1/concept/{conceptid}` - access a specific concept
* `GET /rest/v1/concept/?source={sourceid}` - get concepts that are part of the specified source
* `GET /rest/v1/concept/?collection={collectionid}` - get concepts that are part of the specified collection

## Resource Properties
```
id
uuid
display      # preferred name of current locale
url
names 
   +display
   +uuid
   +name
   +locale
   +localePreferred #False or True
   +conceptNameType #eg FULLY_SPECIFIED
   +nameUrl/links
   +resourceVersion
datatype
   +uuid
   +display #just the name of the datatype eg CODED , NUMERIC
   +datatypeUrl/link
   +name
   +description
   +hl7Abbreviation
   +retired
   +resourceVersion
class
   +uuid
   +display
   +links
   +name
   +description
   +retired
   +resourceVersion
retired
version
source       # e.g. "ciel", "loinc", etc. A collection (uuid/name/url) will be treated as a source
starCount    # possibly remove this??
names { uuid, locale, name, url }
descriptions 
    +uuid
    +display
    +links
    +description
    +locale
    +url
    +resourceVersion
mappings { source, mapType, mapCode, url }         # include inverse mappings (not initial default return)
    +uuid
    +display
    +links
    +conceptReferenceTerm
        >uuid
        >display
        >link
    +conceptMapType
        >uuid
        >display
        >links
answers
    +uuid
    +display
    +links
setMembers
userIds
properties {          # All additional custom properties, possibly including:
  numeric_hi_absolute
  numeric_hi_critical
  numeric_hi_normal
  numeric_low_absolute
  numeric_low_critical
  numeric_low_normal
  units
}
```

### Representations

GET ref | GET default | GET full | POST create | POST update
--- | --- | --- | --- | --- 
uuid <br> source <br> display <br> links <id> | name <br> nameUuid <br> locale <br> localePreferred <br> conceptNameType <br> nameUrl <br> resourceVersion <br> datatypeName <br> datatypeUrl <br> datatypeDescription <br> classUrl <br> className <br> classDescription <br> retired <br> version <br> starCount <br> sourceId <br> sourceName <br> descriptionName <br> descriptionUrl <br> mappingsDisplay <br> mappingsUrl <br> ConceptReferenceTerm (name,uuid,link) <br> conceptMapType (uuid,display,links) <br> answers (uuid,display,url) <br> setMembers (name,url,uuid) <br> userIds <br> properties | name <br> nameUuid <br> locale <br> localePreferred <br> conceptNameType <br> nameUrl <br> resourceVersion <br> datatypeName <br> datatypeUrl <br> datatypeDescription <br> datatypeUuid<br> hl7Abrreviation <br> retired <br> resourceVersion <br> classUuid <br> classUrl <br> className <br> classDescription classRetired <br> classResourceVersion <br> retired <br> version <br> starCount <br> sourceId <br> sourceName <br> sourceUuid <br> descriptionName <br> descriptionUrl <br> descriptionUuid <br> descriptionLocale <br> descriptionResourceVersion <br> mappingsDisplay <br> mappingsUrl <br> mappingsUuid<br> ConceptReferenceTerm (name,uuid,link) <br> conceptMapType (uuid,display,links) <br> answers (uuid,display,url) <br> setMembers (name,url,uuid) <br> userIds <br> properties | name <br> source <br> class <br> datatype  | name <br> source <br> class <br> datatype

## URLs
URL | Description | Response Code
--- | --- | ---
`GET rest/v1/concept` | Get/search all non-retired concepts <br> By default will search the CIEL dictionary| OK / Success <br> Not Found
`GET rest/v1/concept?source={uuid}` | Get/search all non-retired concepts <br> Will show all concepts  in the specified source | OK / Success <br> Not Found
`GET rest/v1/concept/{uuid}` | Get concept with the specified uuid from CIEL | OK / Success <br> Not Found
`GET rest/v1/concept/{uuid}?source={uuid}` | Get concept with the specified uuid from the specified SOURCE | OK / Success <br> Not Found
`POST rest/v1/concept` | Creates a new concept <br> The message must have a concept name, source, class and datatype at minimum <br> In this case it will update CIEL | OK / Success <br> Not Found <br> Duplicate
`POST rest/v1/concept?source={uuid}` | Creates a new concept <br> The message must have a concept name, source, class and datatype at minimum <br> In this case it will update source identified by uuid | OK / Success <br> Not Found <br> Duplicate
`PUT rest/v1/concept/{uuid}` | Updates the existing concept with the specified uuid within CIEL | OK / Success <br> Not Found
`PUT rest/v1/concept/{uuid}?source={uuid}` | Updates the existing concept with the specified uuid within source identified by the UUID | OK / Success <br> Not Found
`DELETE rest/v1/concept/{uuid}?purge` | Deletes the concept with the specified uuid from CIEL | OK / Success <br> Not Found
`DELETE rest/v1/concept/{uuid}?purge&source={uuid}` | Deletes the concept with the specified uuid from the source identified  using the uuid| OK / Success <br> Not Found
`DELETE rest/v1/concept/{uuid}?!purge` | Voids the concept with the specified uuid from CIEL | OK / Success <br> Not Found
`DELETE rest/v1/concept/{uuid}?!purge&source={uuid}` | Voids the concept with the specified uuid from the source identified by the uuid | OK / Success <br> Not Found

~~## Concept Subresources~~

~~Mappings, stars, and comments for a concept may be accessed as a child resource of the concept.~~

### Concept Names

Below is a demonstration of how to access the concept names from the api. You must pass in the `&source={uuid} ` parameter else it will search CIEL dictionary by default

**URLs**

URL | Description 
--- | --- 
` GET /rest/v1/concept/{parentUuid}/name/{uuid}&source={uuid} `  |	 Fetch by unique uuid
` GET /rest/v1/concept/{parentUuid}/name&source={uuid} `  |	 Fetch all non-retired
` POST /rest/v1/concept/{parentUuid}/name&source={uuid} ` |	 Create with properties in request
` POST /rest/v1/concept/{parentUuid}/name/{uuid}&source={uuid} `  | Edit with given uuid, only modifying properties in request
` DELETE /rest/v1/concept/{parentUuid}/name/{uuid}?!purge&source={uuid} ` |	 Retire/Void this object
` DELETE /rest/v1/concept/{parentUuid}/name/{uuid}?purge&source={uuid} ` |	 Delete this object from the database

**Representations**

GET ref | GET default | GET full | POST create | POST update
--- | --- | --- | --- | --- 
uuid <br> display <br> links | uuid <br> display <br> links <br> name <br> locale <br> localePreferred <br> conceptNameType <br> resourceVersion | uuid <br> display <br> links <br> name <br> locale <br> localePreferred <br> conceptNameType <br> resourceVersion <br> auditInfo | name <br> locale <br> localePreferred <br> conceptNameType  | name <br> locale <br> localePreferred <br> conceptNameType

### Concept Descriptions

Below is a demonstration of how to access the concept descriptions from the api. You must pass in the `&source={uuid} ` parameter else it will search CIEL dictionary by default

**URLs**

URL | Description 
--- | --- 
` GET /rest/v1/concept/{parentUuid}/description/{uuid}&source={uuid}` |	 Fetch by unique uuid
` GET /rest/v1/concept/{parentUuid}/description&source={uuid} ` |	 Fetch all non-retired
` POST /rest/v1/concept/{parentUuid}/description&source={uuid} ` |	 Create with properties in request
` POST /rest/v1/concept/{parentUuid}/description/{uuid}&source={uuid}	` | Edit with given uuid, only modifying properties in request
` DELETE /rest/v1/concept/{parentUuid}/description/{uuid}?!purge&source={uuid} ` |	 Retire/Void this object
` DELETE /rest/v1/concept/{parentUuid}/description/{uuid}?purge&source={uuid} ` |	 Delete this object from the database

**Representations**

GET ref | GET default | GET full | POST create | POST update
--- | --- | --- | --- | --- 
uuid <br> display <br> links | uuid <br> display <br> links <br> description <br> locale <br> resourceVersion | uuid <br> links <br> description <br> locale <br> resourceVersion <br> auditInfo | description <br> locale | description <br> locale 

### Output Sample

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

Depending on the concept datatype, variations may be observed in the fields returned. For example the data in a numeric concept (e.g. weight) will have additional parameters for acceptable numeric range and units. This example also demonstrates a **FULL representation** of making a REST call on the URI:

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

Datatypes are a top level resource normalized all OCL sources. In the Apelon search and LOINC search, the data types are not specified. A typical concept search appears as below using Apelon:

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


## ~~Removed~~
URI : Concepts can be viewed in 2 ways (1) as a **sub resource** for collections and sources OR (2) as a **top level resource** <br>
* To access concept as a subresource, one must pass in the name of the source or the id of the collection e.g <br>
` rest/v1/source/ciel/concept ` <br> or <br>
` rest/v1/collection/{1234}/concept `
* As a top level resource <br>
` /rest/v1/concept?source=ciel ` to get concepts in the ciel dictionary <br>
or <br> ` /rest/v1/concept?collection=1234 `  to get concepts in the collections with id 1234
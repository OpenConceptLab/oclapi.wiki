### Overview

The API exposes a representation of a `concept` resource that provides details of the concept from various sources. Concepts are obtained from various `sources` like CIEL, PIH, AMPATH, SNOMED , ICD10 among others.  The Primary concept source for OCL is the CIEL dictionary. Other resources of OCL use concepts eg collections thus these are accessed by passing in a parameter of collection `?collection={collectionid}`.

Example uses:
* `GET /rest/v1/concept?q=malaria` - search concepts for malaria
* `GET /rest/v1/concept/{conceptid}` - access a specific concept
* `GET /rest/v1/concept/?source={sourceid}` - get concepts that are part of the specified source
* `GET /rest/v1/concept/?collection={collectionid}` - get concepts that are part of the specified collection

**URI:** `/rest/v1/concept` 

### Core Properties

```
id
uuid
url
display         # preferred name of current locale
displayLocale
names 
descriptions
datatype
class
answers
isSet           # True or False
setMembers
mappings        # include inverse mappings (not initial default return)
sources         # returns other concepts that have a similar concept
collections     # returns the collections for which this concept is a member of 
retired
version
star    
comments
properties {          # All additional custom properties, possibly including:
  numeric_hi_absolute
  numeric_hi_critical
  numeric_hi_normal
  numeric_low_absolute
  numeric_low_critical
  numeric_low_normal
  units
}
links
auditInfo
resourceVersion
```

### Representations

GET ref | GET default | GET full | POST create | POST update
--- | --- | --- | --- | --- 
id <br> uuid <br> url <br> display <br> source | id <br> uuid <br> url <br> display <br> displayLocale  <br> names  <br> descriptions <br> datatype <br>  class <br> answers <br>  isSet  <br>  setMembers <br>  mappings <br> sources <br> collections <br> retired <br> version <br> star <br> properties <br> links <br> auditInfo <br> resourceVersion  | id <br> uuid <br> url <br> display <br> displayLocale  <br> names  <br> descriptions <br> datatype <br>  class <br> answers <br>  isSet  <br>  setMembers <br>  mappings <br> sources <br> collections <br> retired <br> version <br> star <br> properties <br> links <br> resourceVersion| name <br> source <br> class <br> datatype  | name <br> source <br> class <br> datatype

### URIs

URL | Description | Response Code
--- | --- | ---
`GET rest/v1/concept` | Get/search all non-retired concepts <br> By default will search the CIEL dictionary| OK / Success <br> Not Found
`GET rest/v1/concept?source={uuid}` | Get/search all non-retired concepts <br> Will show all concepts  in the specified source | OK / Success <br> Not Found
`GET rest/v1/concept/{uuid}` | Get concept with the specified uuid from CIEL | OK / Success <br> Not Found
`GET rest/v1/concept/{uuid}?source={uuid}` | Get concept with the specified uuid from the specified SOURCE | OK / Success <br> Not Found
` GET /rest/v1/concept?q=malaria` | search the default dictionary (CIEL) for concept MALARIA <br> an example of searching for a concept by name | OK / Success <br> Not Found
` GET /rest/v1/concept?q=malaria&source={uuid}` | search the specified source for concept MALARIA <br> an example of searching for a concept by name | OK / Success <br> Not Found
`POST rest/v1/concept` | Creates a new concept <br> The message must have a concept name, source, class and datatype at minimum <br> In this case it will update CIEL | OK / Success <br> Not Found <br> Duplicate
`POST rest/v1/concept?source={uuid}` | Creates a new concept <br> The message must have a concept name, source, class and datatype at minimum <br> In this case it will update source identified by uuid | OK / Success <br> Not Found <br> Duplicate
`PUT rest/v1/concept/{uuid}` | Updates the existing concept with the specified uuid within CIEL | OK / Success <br> Not Found
`PUT rest/v1/concept/{uuid}?source={uuid}` | Updates the existing concept with the specified uuid within source identified by the UUID | OK / Success <br> Not Found
`DELETE rest/v1/concept/{uuid}?purge` | Deletes the concept with the specified uuid from CIEL | OK / Success <br> Not Found
`DELETE rest/v1/concept/{uuid}?purge&source={uuid}` | Deletes the concept with the specified uuid from the source identified  using the uuid| OK / Success <br> Not Found
`DELETE rest/v1/concept/{uuid}?!purge` | Voids the concept with the specified uuid from CIEL | OK / Success <br> Not Found
`DELETE rest/v1/concept/{uuid}?!purge&source={uuid}` | Voids the concept with the specified uuid from the source identified by the uuid | OK / Success <br> Not Found

### Output Sample

```
{
   "uuid":"5959AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA",
   "id": "ciel_5959",   
   "url" : "http://www.openconceptlab.org/api/rest/v1/concept/5959AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA", #rem this is default for CIEL else  "http://www.openconceptlab.org/api/rest/v1/concept/5959AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA&source={sourceuuid}"
   "display":"COUGH DURATION",  #refers to the default concept name for local locale
   "displayLocale" : "en",
   "names":[
      {
        "uuid":"3101BBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBB",
        "name":"COUGH DURATION",
        "locale":"en",
        "localePreferred":false,
        "conceptNameType":"FULLY_SPECIFIED"
      }
   ],
   "descriptions":[
      {
         "description":"Question on encounter form, describes cough duration on review of systems.",
         "locale":"en",
         "localePreferred":false
      }
    ],
   "datatype": [
      {
         "uuid":"8d4a48b6-c2cc-11de-8d13-0010c6dffd0f",
         "display":"Coded"
      }
   ],
   "class": [
      {
          "uuid":"8d491e50-c2cc-11de-8d13-0010c6dffd0f",
          "display":"Question"
   },
   "answers":[
      {
         "uuid":"1072AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA",
         "display":"DAYS",
      },
      {
         "uuid":"1073AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA",
         "display":"WEEKS",
      },
      {
         "uuid":"1074AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA",
         "display":"MONTHS",
      }
   ],
   "isSet":false,
   "setMembers" : [],
   "mappings":[ 
      {
         "uuid":"137788ABBBBBBBBBBBBBBBBBBBBBBBBBBBBB",  #can you use this id to get full mapping details from rest/v1/mapping/{uuid}
         "display":"SNOMED NP: 162442009",
         "conceptMapType": "SAME-AS"
      },
      {
         "uuid":"141683ABBBBBBBBBBBBBBBBBBBBBBBBBBBBB",
         "display":"SNOMED MVP: 59591000105007",
         "conceptMapType": "SAME-AS"
      },
      {
         "uuid":"136108ABBBBBBBBBBBBBBBBBBBBBBBBBBBBB",
         "display":"AMPATH: 5959",
         "conceptMapType": "SAME-AS"
      }
   ],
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
    "collections": [
          { "uuid" : "{uuid}",
            "name" : "rapidSMS default" ,
            "link" : "rest/v1/collection/{uuid}"
          }, 
          { "uuid" : "{uuid}",
            "name" : "TEST collection" ,
            "link" : "rest/v1/collection/{uuid}"
          }
    ],
   "retired":false,
   "version":"",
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
                 "comment" : "what is this?"
               }
     ],
   "properties" : [
              {
                  "hiNormal": null,
                  "hiAbsolute": null,
                  "hiCritical": null,
                  "lowNormal": null,
                  "lowAbsolute": null,
                  "lowCritical": null,
                  "units": "",
                  "precise": false,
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
   "auditInfo": [
       {
        "creator": "admin",
        "dateCreated": "2005-02-17T00:00:00.000+0300",
        "changedBy": null,
        "dateChanged": null
       }
   ],
   "resourceVersion":"0.9"
}

```

### Normalization across Sources

OCL has developed in part to provide greater access and functionality to the Columbia International eHealth Laboratory (CIEL) OpenMRS dictionary, which has become the defacto community standard for OMRS implementations worldwide. The dictionary provides interface terminologies, that allow description of the concepts used to collect data in health facilities and in communities using desktops and mobile devices

OCL currently hosts 3 OpenMRS dictionaries: CIEL, AMPATH, and PIH. Each of these source objects are exposed using the OMRS rest service provided as a module by OMRS. 

OCL will concentrate on the interface terminologies, since the reference terminologies have well developed APIs available here:

* [RxNorm API](http://rxnav.nlm.nih.gov/RxNormAPI.html)
* [UMLS API](https://uts.nlm.nih.gov/home.html)
* [LexEVS API](https://gforge.nci.nih.gov/projects/lexevs)

A typical concept search appears as below using **Apelon search** :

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

### ISSUES


## Overview

The API exposes a representation of a `class` resource that identifies a concept as a diagnosis, symptom, drug, procedure, etc. While reference terminologies such as LOINC and ICD-10 each have their own systems of terminology classification, there is significant overlap. OCL provides a unified classification system by normalizing classes from each source dictionary. OCL also supports the `indicator` class for modeling indicators as concepts.

**URI :** `/rest/v1/class`

## Classifications in Existing Dictionaries

Classification of concepts varies between reference sources. For example, the ICD-9 tree has the following branches:
```
     + DISEASES AND INJURIES [001-999.99]
     + PROCEDURES [00-99.99]
     + SUPPLEMENTARY CLASSIFICATION OF EXTERNAL CAUSES OF INJURY AND POISONING [E800-E999.9]
     + SUPPLEMENTARY CLASSIFICATION OF FACTORS INFLUENCING HEALTH STATUS AND CONTACT WITH HEALTH SERVICES [V01-V85.4]
```

The SNOMED CT tree has the following structure (JP- these are not classes, this is the hierarchy):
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

The `indicator` class is used to identify indicators. Refer to ongoing discussion on designing the indicators on this ticket [Indicators](https://github.com/OpenConceptLab/oclapi/issues/11)

### Core Properties
```
uuid
url
display           # Preferred display name based on current locale
displayLocale     # Locale of the display name
names             # All names/synonyms for different locales
descriptions      # All descriptions for different locales
sources           # Indicates the sources in which the class is used
retired
properties        # Additional custom properties, e.g. hl7Code, link
links
auditInfo
    creator       # username
    dateCreated   # datetime
    changedBy     # username
    dateChanged   # datetime
resourceVersion
```


### Representations
GET ref | GET Default | GET full | POST create | POST update
--- | --- | --- | --- | --- |
uuid <br> url <br> display | uuid <br> url <br> display <br> names <br> descriptions <br> sources <br> retired <br> dateCreated <br> lastUpdated <br> properties | uuid <br> url <br> display <br> names <br> descriptions <br> sources <br> retired <br> dateCreated <br> lastUpdated <br> properties <br> resourceVersion <br> auditInfo | name <br> description | name <br> description


### URIs
URL | Description | Response Code
--- | --- | ---
`GET /rest/v1/class` | Get/search all active concept classes in all sources | OK / Success <br> Not Found
`GET /rest/v1/class?source={uuid}` | Get/search all active concept classes in the specified source | OK / Success <br> Not Found
`GET /rest/v1/class/{uuid}` | Fetch details of the specified concept class | OK / Success <br> Not Found
`POST /rest/v1/class` | Creates a new class to the CIEL dictionary stack. <br> The message must have a name as a minimum | OK / Success <br> Not Found <br> Duplicate
`PUT /rest/v1/class/{uuid}` | Update an existing class in CIEL | OK / Success <br> Not Found
`DELETE /rest/v1/class/{uuid}?!purge`  | Retire/void a class specified by the uuid in CIEL| OK / Success <br> Not Found
`DELETE /rest/v1/class/{uuid}?purge`  | Delete a class specified by the uuid in CIEL| OK / Success <br> Not Found

### Output Samples
```

{
    "uuid": "8d492ee0-c2cc-11de-8d13-0010c6dffd0f",
    "url": "http://www.openconceptlab.org/api/rest/v1/class/8d492ee0-c2cc-11de-8d13-0010c6dffd0f",
    "display": "Test",
    "displayLocale": "en",
    "names": [
         { "name": "Test",
           "locale": "en"
           "preferred": "True"
         }
       ],
    "descriptions": [
         { "description": "Acquired during patient encounter",
           "locale" "en",
           "preferred": "True"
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
    "retired": false,
    "properties": [
         "hl7Code": "9393",
         "openmrsResourceVersion": "1.8"
       ],
    "links": [
        {
            "uri": "/rest/v1/class/8d492ee0-c2cc-11de-8d13-0010c6dffd0f",
            "rel": "self"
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
        "dateCreated": "2005-02-17T00:00:00.000+0300",
        "changedBy": null,
        "dateChanged": null
    },
    "resourceVersion": "0.9"
}

```
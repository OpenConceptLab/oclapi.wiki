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

The API exposes a representation of concept classes. Classes are normalized across sources.

**URI :** `/rest/v1/class`

### Core Properties
```
uuid
url
display           # Preferred display name based on current locale
names             # All names/synonyms for different locales
descriptions      # All descriptions and different locales
sources           # Indicates the sources in which the class is used .. Returned as a full representation
retired
dateCreated
dateChanged
changedBy
properties        # Additional custom properties, e.g. hl7Code, link
creator
    +userIds
    +userUrl
    +username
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
    "display": "Misc Order",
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
    "properties": [
         "hl7Code": "9393",
         "link": "http://www.loinc.org"
       ],
    "links": [
        {
            "uri": "NEED-TO-CONFIGURE/ws/rest/v1/conceptclass/8d492ee0-c2cc-11de-8d13-0010c6dffd0f",
            "rel": "self"
        }
    ],
    "resourceVersion": "1.8"
}

```
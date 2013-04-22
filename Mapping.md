### Mapping
Mapping is at the core of OCL in operationalising terminologies and make them functional. For example how does organisation A share data with organisation B ? In the strict sense of mapping , the interface concepts are mapped to reference terminologies eg AMPATH dictionary mapped to SNOMED CT. the CIEL dictionary is the defacto of mapping for OCL and for the larger OMRS community.

The use cases for OCL map be an implementing organisation that is keen on mapping their concepts to other organisations as well as standardized terminologies. For reference terminologies, they are normalized to show direct and inverse mappings as well the position of the current concept in the terminology tree.An example mapping request for LOINC to a local laboratory system would contain
* Lab’s unique order/result code that will be used for mapping
* Orderable test/result name
* Orderable test/result long description
* An indicator if the test is for an order, a result or both
* Panel indicator
* Specimen type/source
* Unit of measure
* Test method
* Result data type (numeric, alpha, alphanumeric)

OCL does not support this granular level of mapping (for which there are other better tools like RELMA for matching ) OCL will allow to retrieve the reference mappings with their inverse mappings too. Moreover, an organisation can retrieve information about how a concept is mapped from all sources available to OCL.

Mapping API resource aids in accessing the Mapping resource (which are both direct and reverse mappings for a concept)

**URI:** `/rest/v1/mapping`

#### Mapping Core Properties
```
display
uuid
conceptReferenceTerm
 +uuid
 +display
 +names
 +conceptSource
     *uuid
     *display
     *url
 +description
 +code
 +version
 +retired
 +url
 +resourceVersion
conceptReferenceTermMap
  +uuid
  +display
  +termA
  +termB
  +conceptMapType
  +auditInfo
  +links
  +resourceVersion
conceptMapType
 +uuid
 +display
 +names(name,locale,preferred)
 +description
 +isHidden #boolean True or false
 +retired
 +url
 +resourceVersion
auditInfo
 +creator [uuid,display,url]
 +dateCreated
url
resourceVersion

```

### Representations

GET ref | GET Default | GET full | POST create | POST update
--- | --- | --- | --- | --- |
uuid <br> display <br> links | uuid <br> display <br> links <br> conceptReferenceTerm <br> conceptReferenceTermMap <br>  conceptMapType <br> url <br> resourceVersion | uuid <br> display <br> links <br> conceptReferenceTerm <br> conceptReferenceTermMap <br>  conceptMapType <br> auditInfo <br> url <br> resourceVersion | **conceptReferenceTerm** <br> +code <br> +conceptSource <br> +name <br> +description <br> +version  <br> **conceptReferenceTermMap** <br> +Term A <br> +Term B  <br> +ConceptMapType | **conceptReferenceTerm** <br> +code <br> +conceptSource <br> +name <br> +description <br> +version  <br> **conceptReferenceTermMap** <br> +Term A <br> +Term B  <br> +ConceptMapType 

#### Mapping URIs

URL | Description | Response Code
--- | --- | ---
`GET rest/v1/mapping?concept=123` | Get all mappings for the specified concept | OK / Success <br> Not Found
`GET /rest/v1/mapping?source=loinc` | Get all Loinc mappings for the concept | OK / Success <br> Not Found
`GET /rest/v1/mapping?concept=123&maptype={mapType}` | Get all mappings of specified map type for concept identified by id 123 | OK / Success <br> Not Found
`POST rest/v1/mapping?concept=123` | Creates new mapping for the specified concept; Message body must contain the source, map type, and map code | OK / Success <br> Not Found <br> Duplicate
`DELETE rest/v1/mapping?concept=123` | Deletes mapping identified by the source and mapCode in the message body | OK / Success <br> Not Found

The above modeling assumes that a mapping does not have a `uuid` and does not support `PUT`.

### Sample Output

```
{
    "results": [
        {
            "display": "AMPATH: 120",
            "uuid": "133983ABBBBBBBBBBBBBBBBBBBBBBBBBBBBB",
            "conceptReferenceTerm": {
                "uuid": "58a5bab8-3a03-3bad-bc8d-336d0e80b656",
                "display": "AMPATH: 120",
                "names": [
                      { "name": "Test",
                        "locale": "en"
                         "preferred": "True"
                      }
                 ],
                "conceptSource": {
                    "uuid": "13ADDDDDDDDDDDDDDDDDDDDDDDDDDDDDDDDD",
                    "display": "AMPATH",
                    "links": [
                        {
                            "uri": "NEED-TO-CONFIGURE/ws/rest/v1/conceptsource/13ADDDDDDDDDDDDDDDDDDDDDDDDDDDDDDDDD",
                            "rel": "self"
                        }
                    ]
                },
                "description": null,
                "code": "120",
                "version": null,
                "retired": false,
                "links": [
                    {
                        "uri": "NEED-TO-CONFIGURE/ws/rest/v1/conceptreferenceterm/58a5bab8-3a03-3bad-bc8d-336d0e80b656",
                        "rel": "self"
                    },
                    {
                        "uri": "NEED-TO-CONFIGURE/ws/rest/v1/conceptreferenceterm/58a5bab8-3a03-3bad-bc8d-336d0e80b656?v=full",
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
                "links": [
                    {
                        "uri": "NEED-TO-CONFIGURE/ws/rest/v1/conceptmaptype/35543629-7d8c-11e1-909d-c80aa9edcf4e",
                        "rel": "self"
                    },
                    {
                        "uri": "NEED-TO-CONFIGURE/ws/rest/v1/conceptmaptype/35543629-7d8c-11e1-909d-c80aa9edcf4e?v=full",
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
                            "uri": "NEED-TO-CONFIGURE/ws/rest/v1/user/3c023ab8-82ff-11e2-96ef-f0def12f7061",
                            "rel": "self"
                        }
                    ]
                },
                "dateCreated": "2010-10-24T13:09:59.000+0300"
            },
            "links": [
                {
                    "uri": "NEED-TO-CONFIGURE/ws/rest/v1/concept/120AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA/mapping/133983ABBBBBBBBBBBBBBBBBBBBBBBBBBBBB",
                    "rel": "self"
                }
            ],
            "resourceVersion": "1.9"
        },
        {
            "display": "ICD-10-WHO: L20.0",
            "uuid": "94448ABBBBBBBBBBBBBBBBBBBBBBBBBBBBBB",
            "conceptReferenceTerm": {
                "uuid": "eeeb7965-0241-361c-9c64-f50f0f9feff1",
                "display": "ICD-10-WHO: L20.0",
                "name": null,
                "conceptSource": {
                    "uuid": "3f65bd34-26fe-102b-80cb-0017a47871b2",
                    "display": "ICD-10-WHO",
                    "links": [
                        {
                            "uri": "NEED-TO-CONFIGURE/ws/rest/v1/conceptsource/3f65bd34-26fe-102b-80cb-0017a47871b2",
                            "rel": "self"
                        }
                    ]
                },
                "description": null,
                "code": "L20.0",
                "version": null,
                "retired": false,
                "links": [
                    {
                        "uri": "NEED-TO-CONFIGURE/ws/rest/v1/conceptreferenceterm/eeeb7965-0241-361c-9c64-f50f0f9feff1",
                        "rel": "self"
                    },
                    {
                        "uri": "NEED-TO-CONFIGURE/ws/rest/v1/conceptreferenceterm/eeeb7965-0241-361c-9c64-f50f0f9feff1?v=full",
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
                "links": [
                    {
                        "uri": "NEED-TO-CONFIGURE/ws/rest/v1/conceptmaptype/35543629-7d8c-11e1-909d-c80aa9edcf4e",
                        "rel": "self"
                    },
                    {
                        "uri": "NEED-TO-CONFIGURE/ws/rest/v1/conceptmaptype/35543629-7d8c-11e1-909d-c80aa9edcf4e?v=full",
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
                            "uri": "NEED-TO-CONFIGURE/ws/rest/v1/user/3c023ab8-82ff-11e2-96ef-f0def12f7061",
                            "rel": "self"
                        }
                    ]
                },
                "dateCreated": "2010-04-25T11:39:31.000+0300"
            },
            "links": [
                {
                    "uri": "NEED-TO-CONFIGURE/ws/rest/v1/concept/120AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA/mapping/94448ABBBBBBBBBBBBBBBBBBBBBBBBBBBBBB",
                    "rel": "self"
                }
            ],
            "resourceVersion": "1.9"
        }
  ]
}

```
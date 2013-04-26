### Overview

The API exposes a representation of a `mapping` resource to show a relationship between 2 concepts. Mapping is essentially a link between tow existing concepts eg  conceptA and conceptB. This relationship has various characteristics like the maptype that are exposed by the API. Mapping API resource aids in accessing the Mapping resource (which are both direct and reverse mappings for a concept)

**URI:** `/rest/v1/mapping`

#### Core Properties

```
uuid
url
conceptA      # ref which includes {uuid/display/links}
conceptB      # ref which includes {uuid/display/links}
mapType       # ref
retired
links
properties
auditInfo
resourceVersion

```

### Representations

GET ref | GET Default | GET full | POST create | POST update
--- | --- | --- | --- | --- |
uuid <br> url | uuid <br> url <br> conceptA <br> conceptB <br> mapType <br> retired <br> links <br> properties <br> resourceVersion | uuid <br> url <br> conceptA <br> conceptB <br> mapType <br> retired <br> links <br> properties <br> auditInfo <br> resourceVersion | **conceptA <br> conceptB <br> mapType** <br> properties  | **conceptA <br> conceptB <br> mapType** <br> properties 

#### Mapping URIs

URL | Description | Response Code
--- | --- | ---
`GET rest/v1/mapping` | Get all active mappings from the CIEL dictionary (default) | OK / Success <br> Not Found
`GET rest/v1/mapping?conceptA=123` | Get all mappings for the specified concept (searches in the ciel dictionary) | OK / Success <br> Not Found
`GET rest/v1/mapping?conceptA=123&source={sourceid}` | Get all mappings for the specified concept (searches in the specified source) | OK / Success <br> Not Found
`GET /rest/v1/mapping?conceptA=123&name=loinc` | Get all Loinc mappings for the concept 123 in the ciel dictionary| OK / Success <br> Not Found 
`GET /rest/v1/mapping?conceptA=123&source={sourceid}&name=loinc` | Get all Loinc mappings for the concept 123 in the ciel dictionary| OK / Success <br> Not Found 
`GET /rest/v1/mapping?conceptA=123&maptype={mapType}` | Get all mappings of specified map type for concept identified by id 123 in the default source (CIEL)| OK / Success <br> Not Found
`POST rest/v1/mapping?conceptA=123` | Creates new mapping for the specified concept in the default source; Message body must contain the source, map type, and map code | OK / Success <br> Not Found <br> Duplicate
`DELETE rest/v1/mapping/uuid?!purge` | Retire/voids mapping identified by the uuid | OK / Success <br> Not Found
`DELETE rest/v1/mapping/uuid?purge` | Deletes mapping identified by the uuid | OK / Success <br> Not Found

### Sample Output

```
{
    "mapping": [
        {
            "uuid": "133983ABBBBBBBBBBBBBBBBBBBBBBBBBBBBB",
            "url": "http://www.openconceptlab.org/api/rest/v1/mapping/133983ABBBBBBBBBBBBBBBBBBBBBBBBBBBBB",
            "conceptA": [
                     {
                        "uuid": "58a5bab8-3a03-3bad-bc8d-336d0e80b656",
                        "display": "AMPATH: 120",
                        "links": "/rest/v1/concept/58a5bab8-3a03-3bad-bc8d-336d0e80b656&source={sourceUuid}"
                    }
                ],
            "conceptB": [
                     {
                        "uuid": "58a5bab8-3bad-3bad-3bad-336d0e80b656",
                        "display": "PIH: 120",
                        "links": "/rest/v1/concept/58a5bab8-3a03-3bad-bc8d-336d0e80b656&source={sourceUuid}"
                    }
                ],
            "mapType": [
                     {
                         "uuid": "35543629-7d8c-11e1-909d-c80aa9edcf4e",
                         "display": "SAME-AS",                    
                          "links": "/rest/v1/maptype/35543629-7d8c-11e1-909d-c80aa9edcf4e"
                     }
             ],
            "retired" : "false",
            "links": [
                     {
                          "uri":"/rest/v1/mapping/133983ABBBBBBBBBBBBBBBBBBBBBBBBBBBBB",
                          "rel":"self"
                     },
                     {
                          "uri":"/rest/v1/mapping/133983ABBBBBBBBBBBBBBBBBBBBBBBBBBBBB?v=full",
                          "rel":"full"
                     }
                ],
            "properties" : [],
            "auditInfo" :  [
                    {
                           "creator": "admin",
                           "dateCreated": "2005-02-17T00:00:00.000+0300",
                           "changedBy": null,
                           "dateChanged": null
                    }
             ],
            "resourceVersion": "1.0"
            },
        ]
   }        
```

### Normalization across Sources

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

To represent Mapping, OCL will normalise the mappings from all sources into the above format(under core properties) by aggregating data from various sources specifically apelon server, LOINC database, and various OMRS implementations 

### Issues

Our ideal API should answer the following questions (This section is here to allow us to think and review the URLs and the API design <br>

1. Is there a relationship between concept A and B? <br>
2. How have all OMRS implementations mapped the concept cough?  (Do we search from the concept resource to get these mappings or should we search through mappings? <br>
3. we use this request `GET rest/v1/mapping?conceptA=123` to Get all mappings for the specified concept (searches in the ciel dictionary) . Is it better to pass in just a concept=uuid, where versus conceptA or conceptB and we can have the results returned for both sets?
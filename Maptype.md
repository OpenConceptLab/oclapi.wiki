### Overview

Terminologies utilise various types of mappings eg SAME AS, NARROWER THAN etc to describe relationships to each other. Both interface and reference terminologies relate to each other using these mapping types. The API exposes a representation of `maptypes` which are normalized across sources.

**URI :** `/rest/v1/maptype `

### Core Properties
```
uuid
url
display
displayLocale
names            # Synonyms, abbreviations, etc.
descriptions
sources           # Indicates sources in which mapType is used
retired
isHidden
properties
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
uuid <br> url <br> display | uuid <br> url <br> display <br> displayLocale <br> names <br> descriptions <br> sources <br> retired <br> isHidden <br> properties <br> links  <br> resourceVersion |  uuid <br> url <br> display <br> displayLocale <br> names <br> descriptions <br> sources <br> retired <br> isHidden <br> properties <br> links  <br> resourceVersion <br> auditInfo | name <br> description | name <br> description

### URIs
URL | Description | Response Code
--- | --- | ---
`GET /rest/v1/maptype` | Get/search active maptypes | OK / Success <br> Not Found
`GET /rest/v1/maptype/?source={source}` | Get/search maptypes in the specified source | OK / Success <br> Not Found
`GET /rest/v1/maptype/{uuid}` | Fetch the specified maptype | OK / Success <br> Not Found
`POST /rest/v1/maptype/` | Creates a new maptype <br> The message must have a name as a minimum | OK / Success <br> Not Found <br> Duplicate
`PUT /rest/v1/maptype/{uuid}` | Updates an existing maptype | OK / Success <br> Not Found
`DELETE /rest/v1/maptype/{uuid}?!purge` | Retire/Void a maptype specified by the uid | OK / Success <br> Not Found
`DELETE /rest/v1/maptype/{uuid}?purge` | Delete a maptype specified by the uid | OK / Success <br> Not Found


### Output Samples
```
{
   "maptype": [
        {
            "uuid": "35543629-7d8c-11e1-909d-c80aa9edcf4e",
            "url" : "http://www.openconceptlab.org/api/rest/v1/maptype/35543629-7d8c-11e1-909d-c80aa9edcf4e"
            "display": "SAME-AS",
            "displayLocale": "en",
            "names": [
                  { "name": "SAME-AS",
                    "locale": "en",
                    "preferred": "True"
                  }
             ],
            "descriptions": [
                    { "description": "equal to ",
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
            "isHidden": false,
            "properties" : [],
            "links": [
                {
                    "uri": "/rest/v1/maptype/35543629-7d8c-11e1-909d-c80aa9edcf4e",
                    "rel": "self"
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
            "resourceVersion": "1.9"
        }
   ]
}

```

### Normalization across sources

**SNOMED CT** provides a mechanism for mapping concepts to other terminologies and classifications. This mapping mechanism consists  of three tables: Cross Map Sets Table, Cross Maps Table and Cross Map Targets Table. A Relationship is an association between two Concepts. The nature of the association  is indicated by a Relationship Type. Each Relationship is represented  by a row in the Relationships Table.

The nature of a Relationship between two Concepts is referred to as the relationship type. The 
RelationshipType field indicates the ConceptID for the concept in  SNOMED that forms the relationship between two other concepts  (ConceptID1 and ConceptID2) 
SNOMED CT has four types of relationships: 

• Defining characteristics are IS_A relationships and defining  attributes. <br>
Example: “PROCEDURE-SITE = Liver” is a defining  characteristic of Liver biopsy. <br>
• Qualifying characteristics are non-defining, qualifying attributes. <br>
• Historical relationships relate inactive concepts to active concepts. For example, a concept may be inactivated because it is a duplicate. In this example a relationship is created when one concept is inactivated and stated to be the “same-as” another concept. <br>
• Additional relationships are other non-defining characteristics, like PART OF which is retained for backward compatibility with SNOMED RT.

No maptype information was obtained for LOINC and ICD10 to contribute to the API design

These datatypes are already normalized within the OCL adopted model of the various maptypes

## Table of Contents
* [Overview](mappings#overview)
* [Get a single mapping](mappings#get-a-single-mapping)
* [List mappings for a concept](mappings#list-mappings-for-a-concept)
* [List mappings across concepts and sources](mappings#list-mappings-across-concepts-and-sources)
* [Create a new mapping](mappings#create-a-new-mapping)
* [Edit a mapping](mappings#edit-a-mapping)
* [Delete mapping](mappings#delete-mapping)



## Overview
The API exposes a representation of `mappings` to represent relationships between 2 concepts. The type of relationship is defined by the `map_type` attribute. Relationships are unidirectional, originating from the `from_concept` to the `to_concept`, even if the inverse mapping is equivalent (e.g. "Same As" relationship). `mappings` are also used to store hierarchical relationships, such as "parent" or "child".

The `from_concept` must be a concept within an OCL source, while the `to_concept` may refer to a concept stored in OCL or to an external code. Regardless, the definition for the source must be defined in OCL. If the `to_concept` refers to a concept in OCL, it is referenced using the `to_concept_url` field. If the `to_concept` refers to an external concept, it is referenced using the `to_source_url`, `to_concept_code`, and `to_concept_name` fields.


### New model
The **from_concept** must always be stored in OCL. There are three types of **to_concepts**:

1. Internal - The **to** concept is stored in OCL
2. External - The **from** source is defined in OCL, but it is just a placeholder
3. External - Neither the **from** source or concept are stored in OCL

Following are the fields that are required to be set for each type above:

| field | type |
| -------------- | ----- |
| to_concept_url | 1 |
| to_concept_code | 2, 3 |
| to_concept_name | |
| to_source_url | 2 |
| to_source_code | 3 |

### Versioning of mappings
`mappings` are attributes of the `from_concept`, therefore when a mapping is added, modified, or removed, a new version of the `from_concept` is created.

### Considerations
* Mappings curated by the user or organization that owns a concept are considered attributes of the concept itself. Meaning, these are mappings that are intended to be distributed along with the concept dictionary. This is differentiated from mappings created by the larger community, which are associated with a concept, but are independent from the source. Currently, this functionality can be simulated by checking if the user that created a mapping owns the source or is a member of the organization that owns the source, but this is not a viable long-term solution.



## Get a single mapping
* Get a single mapping
```
GET /orgs/:org/sources/:source/concepts/:concept/mappings/:mapping/
GET /users/:user/sources/:source/concepts/:concept/mappings/:mapping/
GET /user/sources/:source/concepts/:concept/mappings/:mapping/
```

### Response
* Status: 200 OK
```JSON
{
    "type": "Mapping",
    "uuid": "8d492ee0-c2cc-11de-8d13-0010c6dffd0f",

    "map_type": "Same As",

    "from_source_owner": "Regenstrief",
    "from_source_name": "LOINC",
    "from_concept_code": "32700-7",
    "from_source_url": "https://api.openconceptlab.org/v1/orgs/Regenstrief/sources/LOINC/",
    "from_concept_url": "https://api.openconceptlab.org/v1/orgs/Regenstrief/sources/LOINC/concepts/32700-7/",

    "to_source_owner": "WHO",
    "to_source_name": "ICPC-2",
    "to_concept_code": "A73",
    "to_concept_name": "Malaria",
    "to_source_url": "https://api.openconceptlab.org/v1/orgs/WHO/sources/ICPC-2/",

    "url": "https://api.openconceptlab.org//v1/mappings/8d492ee0-c2cc-11de-8d13-0010c6dffd0f/",

    "created_on": "2008-01-14T04:33:35Z",
    "created_by": "johndoe",
    "updated_on": "2008-02-18T09:10:16Z",
    "updated_by": "johndoe"
}
```



## List mappings for a concept
* List mappings or inverse mappings for a concept
```
GET /user/sources/:source/concepts/:concept/mappings/
GET /users/:user/sources/:source/concepts/:concept/mappings/
GET /orgs/:org/sources/:source/concepts/:concept/mappings/
```
* Parameters
    * **includeInverseMappings** (optional) - "true" or "false"; default is "false"

### Response
* Status: 200 OK
```JSON
[
    {
        "map_type": "Same As",
        "from_concept_url": "https://api.openconceptlab.org/v1/orgs/Regenstrief/sources/LOINC/concepts/32700-7/",
        "to_concept_url": "https://api.openconceptlab.org/v1/orgs/WHO/sources/ICPC-2/concepts/A73/",
        "url": "https://api.openconceptlab.org/v1/orgs/Regenstrief/sources/LOINC/concepts/32700-7/mappings/8d492ee0-c2cc-11de-8d13-0010c6dffd0f/",
    },
    {
        "map_type": "Narrower Than",
        "from_concept_url": "https://api.openconceptlab.org/v1/orgs/Regenstrief/sources/LOINC/concepts/32700-7/",
        "to_concept_code": "A73",
        "to_concept_name": "Malaria",
        "to_source_code": "ICPC-2",
        "url": "https://api.openconceptlab.org/v1/orgs/Regenstrief/sources/LOINC/concepts/32700-7/def3fe-c2cc-11de-8d13-asdf9393930/",
    },
    {
        "map_type": "Same As",
        "to_concept_url": "https://api.openconceptlab.org/v1/orgs/Regenstrief/sources/LOINC/concepts/32700-7/",
        "from_concept_url": "https://api.openconceptlab.org/v1/orgs/WHO/sources/ICPC-2/concepts/A73/",
        "url": "https://api.openconceptlab.org/v1/orgs/Regenstrief/sources/LOINC/concepts/32700-7/mappings/8d492ee0-c2cc-11de-8d13-0010c6dffdea/",
    }
]
```



## List mappings across concepts and sources
* List mappings across all concepts and sources
```
GET /mappings/
```
* Parameters
    * **q** (optional) string - ??
    * **maptype** (optional) string - map_type descriptor, such as "Same As", "Parent", "Child", etc.
    * **includeInverseMappings** (optional) - "true" or "false"; default is "false"
    * Sources
        * **source** (optional) string - comma-separated list of sources for the "from" or "to" source; can be the "code" for the source (e.g. "SNOMED-CT" or "ICPC-2") or the fully specified URL
        * **from_source** (optional) string - comma-separated list of sources for the "from" source; can be the "code" for the source (e.g. "SNOMED-CT" or "ICPC-2") or the fully specified URL
        * **to_source** (optional) string - comma-separated list of sources for the "to" source; can be the "code" for the source (e.g. "SNOMED-CT" or "ICPC-2") or the fully specified URL
    * Concepts
        * **concept** (optional) string - comma-separated list of concepts for the "from" or "to" concept; can be the "code" for the concept (e.g. A57) or the fully-specified URL
        * **from_concept** (optional) string - comma-separated list of concepts for the "from" concept; can be the "code" for the concept (e.g. A57) or the fully-specified URL
        * **to_concept** (optional) string - comma-separated list of concepts for the "to" concept; can be the "code" for the concept (e.g. A57) or the fully-specified URL

### Response
* Status: 200 OK
```JSON
[
    {
        "map_type": "Same As",
        "from_concept_url": "https://api.openconceptlab.org/v1/orgs/Regenstrief/sources/LOINC/concepts/32700-7/",
        "to_concept_url": "https://api.openconceptlab.org/v1/orgs/WHO/sources/ICPC-2/concepts/A73/",
        "url": "https://api.openconceptlab.org/v1/orgs/Regenstrief/sources/LOINC/concepts/32700-7/mappings/8d492ee0-c2cc-11de-8d13-0010c6dffd0f/",
    }
]
```



## Create a new mapping
* Create a new mapping originating from the specified concept
```
POST /user/sources/:source/concepts/:concept/mappings/
POST /users/:user/sources/:source/concepts/:concept/mappings/
POST /orgs/:org/sources/:source/concepts/:concept/mappings/
```
* Note that creating a mapping creates a new version of the `from_concept`
* Input
    * Internal Mapping: `to_concept` is stored in OCL
        * **map_type** (required) string
        * **to_concept_url** (required) string - fully specified url for the concept
    * External Mapping: `to_concept` is not stored in OCL
        * **map_type** (required) string
        * **to_source_code** (required) string - short-code for the external source
        * **to_concept_code** (required) string - code for the to_concept
        * **to_concept_name** (optional) string - name of the to_concept

### Examples
* Internal mapping: `to_concept` is stored in OCL:
```JSON
{
    "map_type": "Same As",
    "to_concept_url": "https://api.openconceptlab.org/v1/orgs/Regenstrief/sources/LOINC/concepts/32700-7/"
}
```
* External mapping: `to_concept` is not stored in OCL:
```JSON
{
    "map_type": "Narrower Than",
    "to_source_url": "https://api.openconceptlab.org/v1/orgs/WHO/sources/ICPC-2/",
    "to_concept_code": "A73",
    "to_concept_name": "Malaria"
}
```

### Response
* Status: 201 Created
* Location: https://api.openconceptlab.org/v1/orgs/IHTSDO/sources/SNOMED-CT/concepts/12845003/mappings/8d492ee0-c2cc-11de-8d13-0010c6dffd0f/
* Returns the JSON representation of the new mapping in the same format as [Get a single mapping](Mapping#get-a-single-mapping)



## Edit a mapping
* Edit a mapping
```
POST /user/sources/:source/concepts/:concept/mappings/:mapping/
POST /users/:user/sources/:source/concepts/:concept/mappings/:mapping/
POST /orgs/:org/sources/:source/concepts/:concept/mappings/:mapping/
```
* Note that editing a mapping creates a new version of the `from_concept`
* Input
    * Internal Mapping: `to_concept` is stored in OCL
        * **map_type** (optional) string
        * **to_concept_url** (optional) string - fully specified url for the concept
    * External Mapping: `to_concept` is not stored in OCL
        * **map_type** (optional) string
        * **to_source_url** (optional) string - fully specified url for the source - note that the source must be defined in OCL
        * **to_concept_code** (optional) string - code for the to_concept
        * **to_concept_name** (optional) string - name of the to_concept

### Examples
* Internal Mapping: `to_concept` is stored in OCL
```JSON
{
    "map_type": "Same As",
    "to_concept_url": "https://api.openconceptlab.org/v1/orgs/Regenstrief/sources/LOINC/concepts/32700-7/"
}
```
* External Mapping: `to_concept` is not stored in OCL
```JSON
{
    "map_type": "Narrower Than",
    "to_source_code": "ICPC-2",
    "to_concept_code": "A73",
    "to_concept_name": "Malaria",
}
```

### Response
* Status: 200 OK
* Returns the updated JSON representation of the mapping in the same format as [Get a single mapping](Mapping#get-a-single-mapping)



## Delete mapping
* Delete a mapping
```
DELETE /user/sources/:source/concepts/:concept/mappings/:mapping/
DELETE /users/:user/sources/:source/concepts/:concept/mappings/:mapping/
DELETE /orgs/:org/sources/:source/concepts/:concept/mappings/:mapping/
```
* Note that deleting a mapping creates a new version of the `from_concept`

### Response
* Status: 204 No Content

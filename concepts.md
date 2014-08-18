## Table of Contents
**Overview**
* [Overview](concepts#overview)

**Concepts**
* [Get a single concept](concepts#get-a-single-concept)
* [List concepts for a specific source](concepts#list-concepts-for-a-specific-source)
* [List concepts across sources](concepts#list-concepts-across-sources)
* [Create new concept](concepts#create-new-concept)
* [Edit concept](concepts#edit-concept)
* [Retire concept](concepts#retire-concept)

**Concept Versions**
* [List versions of a concept](concepts#list-versions-of-a-concept)

**Concept Sub-resources**
* [Concept names](concepts#concept names)
* [Concept descriptions](concepts#concept-descriptions)



## Overview
The API exposes a representation of `concepts`. Concepts are stored in [[Sources]], such as CIEL, ICD-10, or WHO-IMR. [[Collections]] provide versioned containers of references to concepts across sources.

### Concept Shorthand
Concepts are sometimes referred to in shorthand, rather than their fully specified URL:
```
# Get the latest version of a concept
org:source:concept

# Get the concept from a specific version of the source
org:source[sourceVersion]:concept

# Get a specific version of a concept 
org:source:concept[conceptVersion]
```
For example, each pair of concept references point to the same concepts:
```
WHO:ICD-10:A10.9
https://api.openconceptlab.org/v1/orgs/WHO/sources/ICD-10/concepts/A10.9

Regenstrief:LOINC[2.43]:32700-7
https://api.openconceptlab.org/v1/orgs/Regenstrief/sources/LOINC/2.43/concepts/32700-7

MySDO:RainMED:2962[1d35]
https://api.openconceptlab.org/v1/orgs/MySDO/sources/RainMED/concepts/2962/1d35
```

### Versioning of concepts
All changes to concepts are tracked internally. The latest version of a concept is retrieved if no other version identifiers (for the source or concept) are specified. If a source version identifier is specified, then version of the concept at the time the source version was created is used. Alternatively, specific versions of concepts may also be retrieved.

### Considerations
* What is the appropriate modeling for the concept sub-resources? (names, descriptions, mappings)?
* Should the standard concept shorthand refer the latest version of the concept or the concept of the latest source released source version? For example, which url should this shorthand refer to:
    * https://api.openconceptlab.org/v1/orgs/WHO/sources/ICD-10/concepts/A10.9/
    * https://api.openconceptlab.org/v1/orgs/WHO/sources/ICD-10/latest/concepts/A10.9/
* Which fields should be returned for the "reference" version of a concept?
* Searching concepts by mapcode was an important feature in MCL, this needs to be retained, but not clear how with this architecture
* Return mappings with a concept? e.g. superconcepts, sub-concepts, inverse concept associations, etc.
* How to retire concepts?
* Need to double/triple check versioning of concepts...
* IDs and type for names and descriptions?
* Note that "answers" and "questions" are moved to "mappings" with special maptypes
* What about numeric ranges? "hiNormal", "hiAbsolute", "hiCritical", "lowNormal", "lowAbsolute", "lowCritical", "units", "precise"
* Should "deleting a concept" return the updated version set as retired?
* Would be great to allow additional annotation when concepts are retired to indicate to the user which concepts they should use instead. E.g. "retireReason", "alternativeConcepts" fields?



## Get a single concept
* Get the latest version of a single concept of a source owned by an organization or user
```
GET /orgs/:org/sources/:source/concepts/:concept/
GET /users/:user/sources/:source/concepts/:concept/
GET /user/sources/:source/concepts/:concept/
```
* Get the concept from the specified version of the source
```
GET /orgs/:org/sources/:source/:sourceVersion/concepts/:concept/
GET /users/:user/sources/:source/:sourceVersion/concepts/:concept/
GET /user/sources/:source/:sourceVersion/concepts/:concept/
```
* Get a specific version of a concept
```
GET /orgs/:org/sources/:source/concepts/:concept/:conceptVersion/
GET /users/:user/sources/:source/concepts/:concept/:conceptVersion/
GET /user/sources/:source/concepts/:concept/:conceptVersion/
```
* Note that the field "is_latest_concept_version" is `true` if returned concept is the latest version of the concept, and `false` otherwise

### Example Request
* Get the current version of a concept from the WHO:ICD-10
```
GET /orgs/WHO/sources/ICD-10/concepts/A15.1/
```

### Response
* Status: 200 OK
```JSON
{
    "type": "Concept",
    "uuid": "8d492ee0-c2cc-11de-8d13-0010c6dffd0f",
    "id": "A15.1",

    "concept_class": "Diagnosis",
    "datatype": "None",
    "retired": false,

    "display_name": "Tuberculosis of lung, confirmed by culture only",
    "display_locale": "en",

    "names": [
        {
            "name": "Tuberculosis of lung, confirmed by culture only",
            "locale": "en",
            "locale_preferred": "true"
        },
        {
            "name": "Tuberculose pulmonaire, confirmée par culture seulement",
            "locale": "fr",
            "locale_preferred": "true"
        }
    ],
    "descriptions": [
        {
            "description": "Tuberculous bronchiectasis, fibrosis of lung, pneumonia, pneumothorax, confirmed by sputum microscopy with culture only",
            "locale": "en",
            "locale_preferred": "true"
        }
    ],
    "mappings": [
        {
            "map_type": "Same As",
            "from_concept_url": "https://api.openconceptlab.org/v1/orgs/WHO/sources/ICD-10/concepts/A15.1",
            "to_concept_url": "https://api.openconceptlab.org/v1/orgs/WHO/sources/ICPC-2/concepts/A73",
            "url": "https://api.openconceptlab.org/v1/orgs/WHO/sources/ICD-10/concepts/A15.1/mappings/8d492ee0-c2cc-11de-8d13-0010c6dffd0f",
        }
    ],

    "extras": {},

    "source": "ICD-10",
    "owner": "WHO",
    "owner_type": "organization",

    "is_latest_concept_version": "true",
    "version": "abc345jf9fj",
    "previous_version": "10393930df3",

    "url": "https://api.openconceptlab.org/v1/orgs/WHO/sources/ICD-10/concepts/A15.1/",
    "version_url": "https://api.openconceptlab.org/v1/orgs/WHO/sources/ICD-10/concepts/A15.1/abc345jf9fj/",
    "source_url": "https://api.openconceptlab.org/v1/orgs/WHO/sources/ICD-10/",
    "owner_url": "https://api.openconceptlab.org/v1/orgs/WHO/",
    "mappings_url": "https://api.openconceptlab.org/v1/orgs/WHO/sources/ICD-10/concepts/A15.1/mappings/",

    "versions": 9,
    "stars": 6,
    "collections": 2,

    "created_on": "2008-01-14T04:33:35Z",
    "created_by": "johndoe",
    "updated_on": "2008-02-18T09:10:16Z",
    "updated_by": "johndoe"
}
```



## List concepts for a specific source
* List all concepts for an organization's source based on its current state
```
GET /orgs/:org/sources/:source/concepts/
```
* List all concepts for a specific version of a source
```
GET /orgs/:org/sources/:source/:sourceVersion/concepts/
```
* Parameters
    * **verbose** (optional) string - default is false; set to true to return full concept results instead of the concept summary
    * **q** (optional) string - search criteria (searches across mnemonic, and all names and descriptions for the DEFAULT_LOCALE)
    * **sortAsc/sortDesc** (optional) string - sort results according to one of the following attributes: "name", "last_update" (default), "num_stars"
    * **concept_class** (optional) string - filter results to those within a particular concept class, e.g. "laboratory procedure"
    * **datatype** (optional) string - filter results to those of a given datatype, e.g. NEED EXAMPLE
    * **locale** (optional) string - filter results to those with a name for the given locale, e.g. "en", "fr"
    * **includeRetired** (optional) integer - 1 or 0, default 0
    * (??) **mapcode** (optional) string - e.g. IHTSDO:SNOMED-CT:123455 - not clear on the implementation of this using current architecture

### Example
```
GET /orgs/WHO/sources/ICD-10/concepts/?q=tuberculosis
```

### Response
* Status: 200 OK
```JSON
[
     {
        "id": "A15.1",
        "concept_class": "Diagnosis",
        "datatype": "None",
        "retired": false,
        "source": "ICD-10",
        "owner": "WHO",
        "owner_type": "Organization",
        "owner_url": "https://api.openconceptlab.org/orgs/WHO/",
        "display_name": "Tuberculosis of lung, confirmed by culture only",
        "display_locale": "en",
        "version": "abc345jf9fj",
        "is_latest_concept_version": "true",
        "url": "https://api.openconceptlab.org/orgs/WHO/sources/ICD-10/concepts/A15.1/",
        "version_url": "https://api.openconceptlab.org/v1/orgs/WHO/sources/ICD-10/concepts/A15.1/abc345jf9fj/"
    }
]
```



## List concepts across sources
* List concepts across sources from all users and organizations
```
GET /concepts/
```
* Parameters
    * **verbose** (optional) string - default is false; set to true to return full concept results instead of the concept summary
    * **q** (optional) string - search criteria
    * **class** (optional) string
    * **datatype** (optional) string
    * **includeRetired** (optional) integer - 1 or 0, default 0
    * **user** (optional) string - username; cannot be used with org
    * **org** (optional) string - organization name; cannot be used with user
    * (??) **mapcode** (optional) string - e.g. IHTSDO:SNOMED-CT:123455 - not clear on the implementation of this using current architecture

### Example
```
GET /concepts/?q=tuberculosis
```

### Response
* Status: 200 OK
```JSON
[
    {
        "id": "A15.1",
        "concept_class": "Diagnosis",
        "datatype": "None",
        "retired": false,
        "source": "ICD-10",
        "owner": "WHO",
        "owner_type": "Organization",
        "owner_url": "https://api.openconceptlab.org/orgs/WHO/",
        "display_name": "Tuberculosis of lung, confirmed by culture only",
        "display_locale": "en",
        "version": "abc345jf9fj",
        "is_latest_concept_version": "true",
        "url": "https://api.openconceptlab.org/orgs/WHO/sources/ICD-10/concepts/A15.1/",
        "version_url": "https://api.openconceptlab.org/v1/orgs/WHO/sources/ICD-10/concepts/A15.1/abc345jf9fj/"
    }
]
```



## Create new concept
* Create a new concept in a source
```
POST /orgs/:org/sources/:source/concepts/
POST /users/:user/sources/:source/concepts/
POST /user/sources/:source/concepts/
```
* Note that additional properties may be stored in the concept
* Input
    * **id** (required) string - unique identifier for concept, e.g. 145939019, A15.1, etc.
    * **concept_class** (required) string - classification of the concept (e.g. Diagnosis, Procedure, etc.)
    * **datatype** (optional) string - datatype for the concept (e.g. Numeric, String, Coded)
    * **names** (required) list - at least one name is required
        * **name** (required) string - 
        * **locale** (required) string - 2-character language code, e.g. "en", "es"
        * **locale_preferred** (optional) - "true" or "false", default is "false",
        * **type** (optional) - additional name descriptor, such as those used in SNOMED CT
    * **descriptions** (optional) list
        * **description** (required)
        * **locale** (required)
        * **locale_preferred** (optional) - default is "false"
        * **type** (optional) - additional name descriptor, such as those used in SNOMED CT
    * **extras** (optional) json dictionary - additional metadata for the resource

### Example
* `POST /orgs/IHTSDO/sources/SNOMED-CT/concepts/`
```JSON
{
    "id": "12845003",
    "concept_class": "Laboratory Procedure",
    "datatype": "N/A",
    "names": [
        {
            "name": "Malaria smear",
            "locale": "en",
            "locale_preferred": "true",
            "type": "Designated Preferred Name"
        },
        {
            "name": "Malaria smear (procedure)",
            "locale": "en",
            "type": "Full Form of Descriptor"
        }
    ],

    "extras": {
        "UMLS_CUI": "C0200703",
        "ISPRIMITIVE": "1"
    }
}
```

### Response
* Status: 201 Created
* Location: https://api.openconceptlab.org/v1/orgs/IHTSDO/sources/SNOMED-CT/concepts/12845003/
```JSON
{
    "type": "Concept",
    "uuid": "8d492ee0-c2cc-11de-8d13-0010c6dffd02",
    "id": "12845003",

    "concept_class": "Laboratory Procedure",
    "retired": false,

    "names": [
        {
            "name": "Malaria smear",
            "locale": "en",
            "locale_preferred": "true",
            "type": "Designated Preferred Name"
        },
        {
            "name": "Malaria smear (procedure)",
            "locale": "en",
            "type": "Full Form of Descriptor"
        }
    ],

    "source": "SNOMED-CT",
    "owner": "IHTSDO",
    "owner_type": "organization",

    "version": "73jifjibL83",
    "is_latest_concept_version": "true",

    "url": "https://api.openconceptlab.org/orgs/IHTSDO/sources/SNOMED-CT/concepts/12845003/",
    "version_url": "https://api.openconceptlab.org/orgs/IHTSDO/sources/SNOMED-CT/concepts/12845003/73jifjibL83/",
    "source_url": "https://api.openconceptlab.org/orgs/IHTSDO/sources/SNOMED-CT/",
    "owner_url": "https://api.openconceptlab.org/orgs/IHTSDO/",

    "versions": 1,
    "stars": 0,
    "collections": 0,

    "created_on": "2008-01-14T04:33:35Z",
    "created_by": "johndoe",
    "updated_on": "2008-01-14T04:33:35Z",
    "updated_by": "johndoe",

    "extras": {
        "UMLS_CUI": "C0200703",
        "ISPRIMITIVE": "1"
    }
}
```



## Edit concept
* Edit a concept - this creates a new version of the concept
```
POST /orgs/:org/sources/:source/concepts/:concept/
POST /users/:user/sources/:source/concepts/:concept/
POST /user/sources/:source/concepts/:concept/
```
* Note that additional properties may be stored in the concept
* Input
    * **concept_class** (optional) string - classification of the concept (e.g. Diagnosis, Procedure, etc.)
    * **datatype** (optional) string - datatype for the concept (e.g. Numeric, String, Coded)
    * **names** (optional)
        * **name** (optional) string - 
        * **locale** (optional) string - 2-character language code, e.g. "en", "es"
        * **locale_preferred** (optional) - "true" or "false", default is "false",
        * **type** (optional) - additional name descriptor, such as those used in SNOMED CT
    * **descriptions** (optional)
        * **description** (optional)
        * **locale** (optional)
        * **locale_preferred** (optional) - default is "false"
        * **type** (optional) - additional name descriptor, such as those used in SNOMED CT
* For names and descriptions, it looks like these need to be handled as sub-resources

### Response
* Status: 200 OK
* Returns the updated JSON representation of the source (same as above)



## Retire concept
* Retire a concept - note that this does not actually delete the concept; a retired concept is a new version of the concept with "retired" set to true, so that by default it is not returned in searches unless specifically requested. This also indicates to users that the concept should not be used.
```
DELETE /orgs/:org/sources/:source/concepts/:concept/
```

### Response
* Status: 204 No Content



## List versions of a concept
* List all versions of a specific concept
```
GET /orgs/:org/source/:source/concepts/:concept/versions/
```
* Note that the field "is_latest_concept_version" is set to `true` if the version is the latest version of the concept
* Note that the field "is_root_concept_version" is set to `true` if the version is the initial submission (the "root") of the concept
* Parameters
    * **verbose** (optional) string - set to true to include the full concept details along with the version metadata

### Response
* If verbose is "false" (the default), then only the version metadata is returned:
```
Request: GET /orgs/WHO/sources/ICD-10/concepts/A15.1/versions/
Status: 200 OK
```
```JSON
[
    {
        "version": "a93-3j8083-d993mf",
        "previousVersion": "abc345jf9fj",
        "url": "https://api.openconceptlab.org/orgs/WHO/sources/ICD-10/concepts/A15.1/a93-3j8083-d993mf/",
        "previous_version_url": "https://api.openconceptlab.org/orgs/WHO/sources/ICD-10/concepts/A15.1/abc345jf9fj/",
        "version_created_on": "2009-01-14T04:33:35Z",
        "version_created_by": "johndoe",
        "is_latest_concept_version": "true"
    },
    {
        "version": "abc345jf9fj",
        "is_root_concept_version": "true",
        "url": "https://api.openconceptlab.org/v1/orgs/WHO/sources/ICD-10/concepts/A15.1/abc345jf9fj/",
        "version_created_on": "2008-01-14T04:33:35Z",
        "version_replaced_on": "2009-01-14T04:33:35Z",
        "version_created_by": "johndoe"
    }
]
```
* If verbose is "true", then the full concept details are returned with version metadata:
```
Request: GET /orgs/WHO/sources/ICD-10/concepts/A15.1/versions/?verbose=true
Status: 200 OK
```
```JSON
[
    {
        "version": "a93-3j8083-d993mf",
        "previousVersion": "abc345jf9fj",
        "url": "https://api.openconceptlab.org/orgs/WHO/sources/ICD-10/concepts/A15.1/a93-3j8083-d993mf/",
        "previous_version_url": "https://api.openconceptlab.org/orgs/WHO/sources/ICD-10/concepts/A15.1/abc345jf9fj/",
        "version_created_on": "2009-01-14T04:33:35Z",
        "version_created_by": "johndoe",
        "is_latest_concept_version": "true",
        "concept": {
            # Full concept details are included here, the same as if requesting:
            # GET /orgs/WHO/sources/ICD-10/concepts/A15.1/a93-3j8083-d993mf/
        }
    },
    {
        "version": "abc345jf9fj",
        "is_root_concept_version": "true",
        "url": "https://api.openconceptlab.org/v1/orgs/WHO/sources/ICD-10/concepts/A15.1/abc345jf9fj/",
        "version_created_on": "2008-01-14T04:33:35Z",
        "version_replaced_on": "2009-01-14T04:33:35Z",
        "version_created_by": "johndoe",
        "concept": {
            # Full concept details are included here, the same as if requesting:
            # GET /orgs/WHO/sources/ICD-10/concepts/A15.1/abc345jf9fj/
        }
    }
]
```

## Additional Resources
* [RxNorm API](http://rxnav.nlm.nih.gov/RxNormAPI.html)
* [UMLS API](https://uts.nlm.nih.gov/home.html)
* [LexEVS API](https://gforge.nci.nih.gov/projects/lexevs)



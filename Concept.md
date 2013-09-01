* [Overview](Concept#overview)
* [Get a single concept](Concept#get-a-single-concept)
* [List concepts for a specific source](Concept#list-concepts-for-a-specific-source)
* [List concepts across sources](Concept#list-concepts-across-sources)
* [Create new concept](Concept#create-new-concept)
* [Edit concept](Concept#edit-concept)
* [Concept names](Concept#concept names)
* [Concept descriptions](Concept#concept-descriptions)
* [Concept versions](Concept#concept-versions)
* [Retire concept](Concept#retire-concept)



## Overview
The API exposes a representation of `concepts`. Concepts are stored in [[Sources]], such as CIEL, ICD-10, or WHO-IMR. [[Collections]] provide a versioned container of concepets across sources.

In certain cases, concepts are referred to in shorthand, rather than their fully specified URL:
```
[org]:[source]:[concept]
```
For example, these are equivalent:
```
# Shorthand
WHO:ICD-10:A10.9

# REST API url
https://api.openconceptlab.org/v1/orgs/WHO/sources/ICD-10/latest/concepts/A10.9
```

Previous versions of concepts are automatically saved. To refer to a specific version, use the following notation:
```
# Generic
[org]:[source]:[concept]:[version]

# Shorthand
WHO:ICD-10:A10.9:a39nvie9j3IaA0o7

# REST API url
https://api.openconceptlab.org/v1/orgs/WHO/sources/ICD-10/latest/concepts/A10.9/a39nvie9j3IaA0o7
```

### Note on documentation
* This documentation would be too long if it provided examples for each of the methods of accessing concepts. To keep things simple, all examples will use a concept from the latest version of source owned by an organization. Meaning, instead of all this:
```
GET /user/sources/:source/latest/concepts
GET /user/sources/:source/:version/concepts
GET /users/:user/sources/:source/latest/concepts
GET /users/:user/sources/:source/:version/concepts
GET /orgs/:org/sources/:source/latest/concepts
GET /orgs/:org/sources/:source/:version/concepts
```
* ...we will only do this:
```
GET /orgs/:org/sources/:source/latest/concepts
```

### Considerations
* What should be returned for the "reference" version?
* Searching concepts by mapcode was an important feature in MCL, this needs to be retained, but not clear how with this architecture
* Return mappings with a concept? e.g. superconcepts, sub-concepts, inverse concept associations, etc.
* How to retire concepts?
* Need to double/triple check versioning of concepts...
* IDs and type for names and descriptions?
* Note that "answers" and "questions" are moved to "mappings" with special maptypes
* What about numeric ranges? "hiNormal", "hiAbsolute", "hiCritical", "lowNormal", "lowAbsolute", "lowCritical", "units", "precise"

### Resources
* [RxNorm API](http://rxnav.nlm.nih.gov/RxNormAPI.html)
* [UMLS API](https://uts.nlm.nih.gov/home.html)
* [LexEVS API](https://gforge.nci.nih.gov/projects/lexevs)



## Get a single concept
* Get a single concept from the latest version of a source owned by an organization
```
GET /orgs/:org/sources/:source/latest/concepts/:concept
```

### Example Request
* Get the current version of a concept from the latest release of WHO:ICD-10
```
GET /orgs/WHO/sources/ICD-10/latest/concepts/A15.1
```

### Response
* Status: 200 OK
```JSON
{
    "type": "Concept",
    "uuid": "8d492ee0-c2cc-11de-8d13-0010c6dffd0f",
    "id": "A15.1",

    "class": "Diagnosis",
    "datatype": "None",

    "displayName": "Tuberculosis of lung, confirmed by culture only",
    "displayLocale": "en",

    "names": [
        {
            "name": "Tuberculosis of lung, confirmed by culture only",
            "locale": "en",
            "languagePreferred": "true"
        },
        {
            "name": "Tuberculose pulmonaire, confirmée par culture seulement",
            "locale": "fr",
            "languagePreferred": "true"
        }
    ],
    "descriptions": [
        {
            "description": "Tuberculous bronchiectasis, fibrosis of lung, pneumonia, pneumothorax, confirmed by sputum microscopy with culture only",
            "locale": "en",
            "languagePreferred": "true"
        }
    ],

    "source": "ICD-10",
    "owner": "WHO",
    "ownerType": "organization",

    "version": "abc345jf9fj",
    "previousVersion": "10393930df3",
    "rootVersion": "193nf3nkf939r",

    "url": "https://api.openconceptlab.org/orgs/WHO/sources/ICD-10/latest/concepts/A15.1",
    "sourceUrl": "https://api.openconceptlab.org/orgs/WHO/sources/ICD-10",
    "ownerUrl": "https://api.openconceptlab.org/orgs/WHO",

    "versions": 9,
    "stars": 6,

    "createdOn": "2008-01-14T04:33:35Z",
    "updatedOn": "2008-02-18T09:10:16Z"
}
```



## List concepts for a specific source
* List all concepts for the latest release of an organization's source
```
GET /orgs/:org/sources/:source/latest/concepts/:concept
```
* Parameters
    * **q** (optional) string - search criteria
    * **class** (optional) string
    * **datatype** (optional) string
    * **includeRetired** (optional) integer - 1 or 0, default 0
    * (??) **mapcode** (optional) string - e.g. IHTSDO:SNOMED-CT:123455 - not clear on the implementation of this using current architecture

### Example
```
GET /orgs/WHO/sources/ICD-10/latest/concepts?q=tuberculosis
```

### Response
* Status: 200 OK
```JSON
[
     {
        "id": "A15.1",
        "class": "Diagnosis",
        "datatype": "None",
        "source": "ICD-10",
        "owner": "WHO",
        "ownerType": "organization",
        "displayName": "Tuberculosis of lung, confirmed by culture only",
        "displayLocale": "en",
        "url": "https://api.openconceptlab.org/orgs/WHO/sources/ICD-10/latest/concepts/A15.1"
    }
]
```



## List concepts across sources
* List concepts across sources from all users and organizations
```
GET /concepts
```
* Parameters
    * **q** (optional) string - search criteria
    * **class** (optional) string
    * **datatype** (optional) string
    * **includeRetired** (optional) integer - 1 or 0, default 0
    * **user** (optional) string - username; cannot be used with org
    * **org** (optional) string - organization name; cannot be used with user
    * (??) **mapcode** (optional) string - e.g. IHTSDO:SNOMED-CT:123455 - not clear on the implementation of this using current architecture

### Example
```
GET /concepts?q=tuberculosis
```

### Response
* Status: 200 OK
```JSON
[
    {
        "id": "A15.1",
        "class": "Diagnosis",
        "datatype": "None",
        "source": "ICD-10",
        "owner": "WHO",
        "ownerType": "organization",
        "displayName": "Tuberculosis of lung, confirmed by culture only",
        "displayLocale": "en",
        "url": "https://api.openconceptlab.org/orgs/WHO/sources/ICD-10/latest/concepts/A15.1"
    }
]
```



## Create new concept
* Create a new concept on the latest version of a source
```
POST /orgs/:org/sources/:source/latest/concepts
POST /users/:user/sources/:source/latest/concepts
POST /user/sources/:source/latest/concepts
```
* Do we support creating concepts on previous versions of a source or only "latest"?
* Note that additional properties may be stored in the concept
* Input
    * **id** (required) string - unique identifier for concept, e.g. 145939019, A15.1, etc.
    * **class** (required) string - classification of the concept (e.g. Diagnosis, Procedure, etc.)
    * **datatype** (optional) string - datatype for the concept (e.g. Numeric, String, Coded)
    * **names** (required) - at least one name is required
        * **name** (required) string - 
        * **locale** (required) string - 2-character language code, e.g. "en", "es"
        * **localePreferred** (optional) - "true" or "false", default is "false",
        * **type** (optional) - additional name descriptor, such as those used in SNOMED CT
    * **descriptions** (optional)
        * **description** (required)
        * **locale** (required)
        * **localePreferred** (optional) - default is "false"
        * **type** (optional) - additional name descriptor, such as those used in SNOMED CT

### Example
* `POST /orgs/IHTSDO/sources/SNOMED-CT/latest/concepts`
```JSON
{
    "id": "12845003",
    "class": "Laboratory Procedure",
    "names": [
        {
            "name": "Malaria smear",
            "locale": "en",
            "localePreferred": "true",
            "type": "Designated Preferred Name"
        },
        {
            "name": "Malaria smear (procedure)",
            "locale": "en",
            "type": "Full Form of Descriptor"
        }
    ],
    "UMLS_CUI": "C0200703",
    "ISPRIMITIVE": "1"
}
```

### Response
* Status: 201 Created
* Location: https://api.openconceptlab.org/v1/orgs/IHTSDO/sources/SNOMED-CT/latest/concepts/12845003
```JSON
{
    "type": "Concept",
    "uuid": "8d492ee0-c2cc-11de-8d13-0010c6dffd02",
    "id": "12845003",

    "class": "Laboratory Procedure",

    "names": [
        {
            "name": "Malaria smear",
            "locale": "en",
            "localePreferred": "true",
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
    "ownerType": "organization",

    "version": "73jifjibL83",
    "rootVersion": "73jifjibL83",

    "url": "https://api.openconceptlab.org/orgs/IHTSDO/sources/SNOMED-CT/latest/concepts/12845003",
    "sourceUrl": "https://api.openconceptlab.org/orgs/IHTSDO/sources/SNOMED-CT",
    "ownerUrl": "https://api.openconceptlab.org/orgs/IHTSDO",

    "versions": 1,
    "stars": 0,

    "createdOn": "2008-01-14T04:33:35Z",
    "updatedOn": "2008-01-14T04:33:35Z"

    "UMLS_CUI": "C0200703",
    "ISPRIMITIVE": "1"
}
```



## Edit concept
* Edit a concept - this creates a new version of the concept
```
POST /orgs/:org/sources/:source/latest/concepts/:concept
POST /users/:user/sources/:source/latest/concepts/:concept
POST /user/sources/:source/latest/concepts/:concept
```
* Do we support editing concepts on previous versions of a source or only "latest"?
* Note that additional properties may be stored in the concept
* Input
    * **class** (optional) string - classification of the concept (e.g. Diagnosis, Procedure, etc.)
    * **datatype** (optional) string - datatype for the concept (e.g. Numeric, String, Coded)
    * **names** (optional)
        * **name** (optional) string - 
        * **locale** (optional) string - 2-character language code, e.g. "en", "es"
        * **localePreferred** (optional) - "true" or "false", default is "false",
        * **type** (optional) - additional name descriptor, such as those used in SNOMED CT
    * **descriptions** (optional)
        * **description** (optional)
        * **locale** (optional)
        * **localePreferred** (optional) - default is "false"
        * **type** (optional) - additional name descriptor, such as those used in SNOMED CT
* For names and descriptions, it looks like these need to be handled as sub-resources

### Response
* Status: 200 OK
* Returns the updated JSON representation of the source (same as above)



## Concept names



## Concept descriptions



## Concept versions



## Retire concept
```
DELETE /orgs/:org/sources/:source/latest/concepts/:concept
```



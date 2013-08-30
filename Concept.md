#### Overview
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



#### Note on documentation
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



#### Get a single concept
* Get a single concept from the latest version of a source owned by an organization
```
GET /orgs/:org/sources/:source/latest/concepts
```

##### Example Request
```
GET /orgs/WHO/sources/ICD-10/latest/concepts/A15.1
```

##### Response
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

    "version": "abc345jf9fj",
    "previousVersion": "10393930df3",
    "rootVersion": "193nf3nkf939r",

    "url": "https://api.openconceptlab.org/orgs/WHO/sources/ICD-10/latest/concepts/A15.1",
    "versionUrl": "https://api.openconceptlab.org/orgs/WHO/sources/ICD-10/a73ji3PhjeH1j39F",
    "sourceUrl": "https://api.openconceptlab.org/orgs/WHO/sources/ICD-10"

    "versions": 9,
    "stars": 6,

    "createdOn": "2008-01-14T04:33:35Z",
    "updatedOn": "2008-02-18T09:10:16Z"
}
```



#### Resources
* [RxNorm API](http://rxnav.nlm.nih.gov/RxNormAPI.html)
* [UMLS API](https://uts.nlm.nih.gov/home.html)
* [LexEVS API](https://gforge.nci.nih.gov/projects/lexevs)



#### Considerations
* Return mappings from here too? e.g. superconcepts, sub-concepts, inverse concept associations, etc.
* How to retire concepts?
* Need to double/triple check versioning of concepts...
* IDs and type for names and descriptions?
* Note that "answers" and "questions" are moved to "mappings" with special maptypes
* What about numeric ranges? "hiNormal", "hiAbsolute", "hiCritical", "lowNormal", "lowAbsolute", "lowCritical", "units", "precise"



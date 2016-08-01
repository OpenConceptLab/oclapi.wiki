## Table of Contents
**Overview**
* [Overview](collections#overview)

**Collections**
* [Get a single collection](collections#get-a-single-collection)
* [List all collections for a specific user or organization](collections#list-all-collections-for-a-specific-user-or-organization)
* [List all public collections](collections#list-all-public-collections)
* [Create collection](collections#create-collection)
* [Edit a collection](collections#edit-a-collection)
* [Deactivate a collection](collections#deactivate-a-collection)

**Concept References**
* [List concepts in a collection](collections#list-concepts-in-a-collection)
* [Get single concept from a collection](collections#get-single-concept-from-a-collection)
* [Add concept reference to a collection](collections#add-concept-reference-to-a-collection)
* [Remove concept reference from a collection](collections#remove-concept-reference-from-a-collection)

**Collection Versions**
* [Get the latest version of a collection](collections#get-the-latest-version-of-a-collection)
* [Get single version of a collection](collections#get-single-version-of-a-collection)
* [List children of a collection version](collections#list-children-of-a-collection-version)
* [List all versions of a collection](collections#list-all-versions-of-a-collection)
* [Create new version of a collection](collections#create-new-version-of-a-collection)
* [Edit a version of a collection](collections#edit-a-version-of-a-collection)
* [Deactivate a version of a collection](collections#deactivate-a-version-of-a collection)



## Overview
The API exposes a representation of `collections`, which are versioned containers of references to `concepts` and `mappings`. Note that `sources` are used to actually author `concepts` and `mappings`, whereas `collections` are used to organize existing `concepts` and `mappings` into useful logical groupings, such as a diabetes value set or a Community Maternal-Child Starter Set. Collections reference concepts and mappings by combining one or more expressions return concepts and mappings. Some expressions are processed dynamically, meaning that the contents of a collection may change automatically.


### Expressions 
* Collections may contain any number of expressions that can be evaluated to lists of concepts or mappings. Expressions follow the rest API syntax. For example:
    * Expressions to add individual concepts:
        * Latest version of a concept: `/orgs/:org/sources/:source/concepts/:concept/`
        * Concept from a specific source version: `/orgs/:org/sources/:source/:sourceVersion/concepts/:concept/`
        * Specific concept version: `/orgs/:org/sources/:source/concepts/:concept/:conceptVersion/`
    * Expressions to add individual mappings:
        * Latest version of a concept: `/orgs/:org/sources/:source/mappings/:mapping/`
        * Concept from a specific source version: `/orgs/:org/sources/:source/:sourceVersion/mappings/:mapping/`
        * Specific concept version: `/orgs/:org/sources/:source/concepts/:mapping/:mappingVersion/`
    * Expressions to add concepts from a source or collection:
        * All concepts from head of source: `/orgs/:org/sources/:source/concepts/`
        * All concepts from specific source version: `/orgs/:org/sources/:source/:sourceVersion/concepts/`
        * All concepts from head of collection: `/orgs/:org/collections/:collection/concepts/`
        * All concepts from specific collection version: `/orgs/:org/collections/:collection/:collectionVersion/concepts/`
    * Expressions to add mappings from a source or collection:
        * All mappings from head of source: `/orgs/:org/collections/:collection/mappings/`
        * All concepts from specific mapping version: `/orgs/:org/collections/:collection/:collectionVersion/mappings/`
        * All concepts from head of collection: `/orgs/:org/collections/:collection/mappings/`
        * All concepts from specific collection version: `/orgs/:org/collections/:collection/:collectionVersion/mappings/`
    * Expressions to add all mappings for a concept:
        * All direct mappings for a concept owned by the same source as the concept: `/orgs/:org/sources/:source/concepts/:concept/mappings/`
        * All direct and inverse mappings for a concept owned by the same source as the concept: `/orgs/:org/sources/:source/concepts/:concept/mappings/?includeInverseMappings=true`
        * All public mappings for a concept: `/mappings/?fromConcept=:concept`
* Parameters or filters may be included to filter the results. For example:
    * All public concepts matching search criteria: `/concepts/?q=malaria`
    * All concepts from a single source matching search criteria: `/orgs/CIEL/sources/CIEL/concepts/?class=Drug`



### Considerations
* Collections may contain concepts that share the same code, which means that the only way to ensure unique identification of a concept within a collection is to also specify its owner and source or to assign a new ID that is used only within the collection.
    * Here are examples of using the fully specified owner, repository and ID to reference a concept within a collection:
        * `/orgs/CIEL/collections/DiabetesStarterSet/concepts/CIEL:CIEL:1234/`
        * `/orgs/CIEL/collections/DiabetesStarterSet/concepts/OCL:MaternalHealthCoreDataset:1234/`
* Mapping IDs are not meaningful to users, but are unique across all of OCL. So there are at least two options for referencing a mapping:
    * `/orgs/CIEL/collections/DiabetesStarterSet/mappings/kdi03993fkie919u1/`
    * `/orgs/CIEL/collections/DiabetesStarterSet/mappings/CIEL:CIEL:ad99jf[MyOrg:MySource:Same-As]WHO:ICD-10:A01.1/`
* It may be useful to also be able to add all concepts and mappings from a source or collection with a single expression:
    * All concepts and mappings from a source: `/orgs/:org/sources/:source/`
    * All concepts and mappings from a specific source version: `/orgs/:org/sources/:source/:sourceVersion/`
    * All concepts and mappings from a collection: `/orgs/:org/collections/:collection/`
    * All concepts and mappings from a specific collection version: `/orgs/:org/collections/:collection/:collectionVersion/`



### Versioning of collections
* The current state of a collection's metadata and all of its referenced resources is referred to as the `head`. All changes to a collection's metadata or references are made to the `head`, and prior collection versions are not affected. The most recent state of a collection's metadata and resource references are used when no collection version is stated.
* At any  time, the current state of a collection may be saved by creating a new collection version (e.g. POST /orgs/:org/collections/:collection/versions/). Metadata and resource references from a prior version of a collection may be retrieved by explicitly stating a version number (e.g. GET /orgs/:org/collections/:collection/:version/ or GET /orgs/:org/collections/:collection/:version/concepts/).



### Future Considerations
* Collections should support multi-lingual collection names and descriptions in the future



## Get a single collection
* Get a public collection owned by a user
```
GET /users/:user/collections/:collection/
```
* Get a public collection owned by an organization
```
GET /orgs/:org/collections/:collection/
```
* Get a public or private source owned by the authenticated user
```
GET /user/collections/:collection/
```

### Response
```
Status: 200 OK
```
```JSON
{
    "type": "Collection",
    "uuid": "8d492ee0-c2cc-11de-8d13-0010c6dffd0f",
    "id": "Community-MCH",
    "external_id": "",

    "short_code": "Community-MCH",
    "name": "Community-MCH Core Dataset",
    "full_name": "Community Maternal-Child Health Core Dataset",
    "collection_type": "Core Dataset",
    "public_access": "View",
    "supported_locales": "en,es",
    "website": "",
    "description": "",

    "extras": {},

    "owner": "OCL",
    "owner_type": "Organization",
    "owner_url": "/orgs/OCL/",

    "url": "/orgs/OCL/collections/Community-MCH/",
    "versions_url": "/orgs/OCL/collections/Community-MCH/versions/",
    "concepts_url": "/orgs/OCL/collections/Community-MCH/concepts/",
    "mappings_url": "/orgs/OCL/collections/Community-MCH/mappings/",

    "versions": 4,

    "created_on": "2008-01-14T04:33:35Z",
    "created_by": "johndoe",
    "updated_on": "2008-02-18T09:10:16Z",
    "updated_by": "johndoe"
}
```



## List all collections for a specific user or organization
* List public collections owned by a user
```
GET /users/:user/collections/
```
* List public collections owned by an organization 
```
GET /orgs/:org/collections/
```
* List public and private collections owned by the authenticated user
```
GET /user/collections/
```
* Parameters
    * **q** (optional) string - Search criteria (searches across: "name", "full_name" and "description")
    * **sortAsc/sortDesc** (optional) string - Sort the results along one of these fields: "bestMatch" (default), "name", "last_update"
    * **collectionType** (optional) string - Filter results to a particular collection type, e.g. "Subset", "Value Set"
    * **locale** (optional) string - Filter results to the ones that include a particular locale in their supported locales, e.g. "en", "fr".
    * **updatedSince** (optional) string


### Response
```
Status: 200 OK
```
```JSON
[
    {
        "id": "Community-MCH",
        "name": "Community-MCH Core Dataset",
        "url": "/orgs/OCL/collections/Community-MCH/",
        "owner": "OCL",
        "owner_type": "Organization",
        "owner_url": "/orgs/OCL/"
    }
]
```



## List all public collections
* Use the `/collections/` endpoint to list or search public collections across users and organizations
```
GET /collections/
```

* If authenticated, non-public collections to which the user has access will also be returned
* Parameters
    * **q** (optional) string - Search criteria (searches across: "name", "full_name" and "description")
    * **sortAsc/sortDesc** (optional) string - Sort the results along one of these fields: "name", "last_update" (default)
    * **collection_type** (optional) string - Filter results to a particular collection type, e.g. "Subset", "Value Set"
    * **locale** (optional) string - Filter results down to the ones that include a particular locale in their supported locales, e.g. "en", "fr".
    * **updatedSince** (optional) string


### Response
```
Status: 200 OK
```
```JSON
[
    {
        "id": "Community-MCH",
        "name": "Community-MCH Core Dataset",
        "url": "/orgs/OCL/collections/Community-MCH/",
        "owner": "OCL",
        "owner_type": "Organization",
        "owner_url": "/orgs/OCL/"
    }
]
```



## Create collection
* Create new collection owned by the authenticated user
```
POST /user/collections/
```
* Create new collection owned by the specified organization - Note that the authenticated user must have appropriate access to the organization
```
POST /orgs/:org/collections/
```
* Notes
    * "id" is automatically set based on the value of "short_code" - "id" cannot be modified after the collection has been created
    * The collection "id" must be within a specific owner's sources and collections - meaning a collection "id" may be reused by other users and organizations
* Input
    * **short_code** (required) string - mnemonic used to identify the collection in the URL (usually an acronym e.g. Community-MCH)
    * **external_id** (optional) string - external ID used for import/export
    * **name** (required) string - Commonly used name for the collection
    * **full_name** (optional) string - fully specified name of the collection; automatically set to the value of "name" if blank
    * **collection_type** (optional) string - Collection type descriptor
    * **public_access** (optional) string - "View" (default), "Edit", "None"
    * **supported_locales** (optional) string - comma-separated list of 2-letter language codes supported by the collection (e.g. "en,es,sw"); default is "en"
    * **website** (optional) string - website for more information on the collection
    * **description** (optional) string - description of the collection
    * **extras** (optional) json dictionary - additional metadata for the resource
```JSON
{
    "short_code": "Community-MCH",
    "name": "Community-MCH Core Dataset",
    "full_name": "Community Maternal-Child Health Core Dataset",
    "collection_type": "Core Dataset",
    "public_access": "View",
    "supported_locales": "en,es"
}
```

### Response
* Status: 201 Created
* Location: http://api.openconceptlab.com/OCL/collections/Community-MCH/
```JSON
{
    "type": "Collection",
    "uuid": "8d492ee0-c2cc-11de-8d13-0010c6dffd0f",
    "id": "Community-MCH",
    "external_id": "",

    "short_code": "Community-MCH",
    "name": "Community-MCH Core Dataset",
    "full_name": "Community Maternal-Child Health Core Dataset",
    "collection_type": "Core Dataset",
    "public_access": "View",
    "supported_locales": "en,es",
    "website": "",
    "description": "",

    "extras": {},

    "owner": "OCL",
    "owner_type": "Organization",
    "owner_url": "/orgs/OCL/",

    "url": "/orgs/OCL/collections/Community-MCH/",
    "versions_url": "/orgs/OCL/collections/Community-MCH/versions/",
    "concepts_url": "/orgs/OCL/collections/Community-MCH/concepts/",
    "mappings_url": "/orgs/OCL/collections/Community-MCH/mappings/",

    "versions": 0,

    "created_on": "2008-01-14T04:33:35Z",
    "created_by": "johndoe",
    "updated_on": "2008-01-14T04:33:35Z",
    "updated_by": "johndoe"
}
```



## Edit a collection
* Partial update of a collection owned by the authenticated user
```
POST /user/collections/:collection/
```
* Partial update of a collection owned by an organization - Note that authenticated user must have admin access to the organization
```
POST /orgs/:org/collections/:collection/
```
* Notes
    * The "id" of the source cannot be updated after it has been created, even if "short_code" is modified
* Input
    * **external_id** (optional) string - external ID used for import/export
    * **name** (optional) string - Commonly used name for the collection
    * **short_code** (optional) string - short version of the collection name (usually an acronym e.g. Community-MCH) used to identify the collection in the URL
    * **full_name** (optional) string - fully specified name of the collection; automatically set to the value of "name" if blank
    * **collection_type** (optional) string - Collection type descriptor
    * **public_access** (optional) string - "View" (default), "Edit", "None"
    * **supported_locales** (optional) string - comma-separated list of 2-letter language codes supported by the collection (e.g. "en,es,sw"); default is "en"
    * **website** (optional) string - website for more information on the collection
    * **description** (optional) string - description of the collection
    * **extras** (optional) json dictionary - additional metadata for the resource
```JSON
{
    "short_code": "Community-MCH",
    "name": "Community-MCH Core Dataset",
    "full_name": "Community Maternal-Child Health Core Dataset",
    "public_access": "View",
    "supported_locales": "en,es"
}
```

### Response
* Status: 200 OK
* Returns the detailed JSON representation of the updated collection - same as `GET /user/collections/:collection/`



## Deactivate a collection
* Deactivate the specified collection owned by the authenticated user
```
DELETE /user/collections/:collection/
```
* Deactivate the specified collection owned by an organization - the authenticated user must have admin privileges for the organization
```
DELETE /orgs/:org/collections/:collection/
```
* Notes
    * This only **deactivates** the collection using an internal flag. This effectively hides the organization and any data or metadata it owns, but does not delete it from the system.
    * Authentication information for a user with administrative access to the collection must be passed with the request. E.g. `curl -u "username" "/users/johndoe/"`

### Response
* Status: 204 No Content



# Documentation below is out of date



## List concepts in a collection
* List concepts referenced by the latest version of a collection
```
GET /orgs/:org/collections/:collection/concepts/
GET /users/:user/collections/:collection/concepts/
GET /user/collections/:collection/concepts/
```
* List concepts referenced by a specific version of a collection
```
GET /orgs/:org/collections/:collection/:version/concepts/
GET /users/:user/collections/:collection/:version/concepts/
GET /user/collections/:collection/:version/concepts/
```
* Parameters
    * **reference** (optional) string - set to "true" to return the concept references instead of the actual concepts; "false" by default
    * **q** (optional) string - Search criteria
    * **class** (optional) string -
    * **datatype** (optional) string
    * **includeRetired** (optional) integer - 1 or 0, default 0
    * (??) **mapcode (optional) string - e.g. IHTSDO:SNOMED-CT:123455

### Examples
* List concepts in the latest version of a collection
```
GET /orgs/CIEL/collections/StarterSet/concepts/
```
* List concepts in a specific version of a collection
```
GET /orgs/CIEL/collections/StarterSet/v1.0/concepts/
```

### Response
* If "reference" is "false" (the default), then the actual concepts are returned:
```
Request: GET /orgs/:org/collections/:collection/concepts/
Status: 200 OK
```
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
        "owner_url": "/orgs/WHO/sources/ICD-10/",
        "display_name": "Tuberculosis of lung, confirmed by culture only",
        "display_locale": "en",
        "version": "abc345jf9fj",
        "is_latest_concept_version": "true",
        "url": "/orgs/WHO/sources/ICD-10/concepts/A15.1/",
        "version_url": "/orgs/WHO/sources/ICD-10/concepts/A15.1/abc345jf9fj/"
    }
]
```
* If "reference" is set to "true", only the concept reference text is returned. NOTE: Concepts reference urls may point to the latest version of a concept, a concept from a specific source version, or a specific concept version
```
Request: GET /orgs/:org/collections/:collection/concepts/?reference=true
Status: 200 OK
```
```JSON
[
     {
        "concept_reference_id": "123",
        "concept_reference_url": "/orgs/WHO/sources/ICD-10/concepts/A15.1/",
        "url": "/orgs/OCL/collections/Community-MCH/concepts/123/",
        "collection_url": "/orgs/OCL/collections/Community-MCH/",
        "collection": "Community-MCH",
        "collection_owner": "OCL",
        "collection_owner_type": "Organization",

        "created_on": "2008-01-14T04:33:35Z",
        "created_by": "johndoe",
        "updated_on": "2008-01-14T04:33:35Z",
        "updated_by": "johndoe"
     },
     {
        "concept_reference_id": "143293",
        "concept_reference_url": "/orgs/CIEL/sources/CIEL/v1.1.12/concepts/143293/",
        "url": "/orgs/OCL/collections/Community-MCH/concepts/143293/",
        "collection_url": "/orgs/OCL/collections/Community-MCH/",
        "collection": "Community-MCH",
        "collection_owner": "OCL",
        "collection_owner_type": "Organization",

        "created_on": "2008-01-14T04:33:35Z",
        "created_by": "johndoe",
        "updated_on": "2008-01-14T04:33:35Z",
        "updated_by": "johndoe"
     },
     {
        "concept_reference_id": "1242",
        "concept_reference_url": "/orgs/RwandaMOH/sources/MaternalHealth/concepts/1242/abc345jf9fj/",
        "url": "/orgs/OCL/collections/Community-MCH/concepts/123/",
        "collection_url": "/orgs/OCL/collections/Community-MCH/",
        "collection": "Community-MCH",
        "collection_owner": "OCL",
        "collection_owner_type": "Organization",

        "created_on": "2008-01-14T04:33:35Z",
        "created_by": "johndoe",
        "updated_on": "2008-01-14T04:33:35Z",
        "updated_by": "johndoe"
     }
]
```



## Get single concept from a collection
* Get a single concept from a collection. Note that the version of the concept returned is determined by the concept reference stored in the collection.
```
GET /orgs/:org/collections/:collection/concepts/:concept_reference_id/
GET /users/:user/collections/:collection/concepts/:concept_reference_id/
GET /user/collections/:collection/concepts/:concept_reference_id/
```
* Get a single concept reference url from a collection.
```
GET /orgs/:org/collections/:collection/concepts/:concept_reference_id/?reference=true
GET /users/:user/collections/:collection/concepts/:concept_reference_id/?reference=true
GET /user/collections/:collection/concepts/:concept_reference_id/?reference=true
```
* Note that the field "is_latest_concept_version" is `true` if returned concept is the latest version of the concept, and `false` otherwise

### Example Request
* Get a single concept from a collection
```
GET /orgs/OCL/collections/Community-MCH/concepts/1234/
```
* Get the concept reference url for a single concept from a collection
```
GET /orgs/OCL/collections/Community-MCH/concepts/1234/?reference=true
```

### Response
* Get a single concept reference from a collection
```
Request: GET /orgs/:org/collections/:collection/concepts/:concept_reference_id/?reference=true
Status: 200 OK
```
```JSON
{
    "concept_reference_id": "123",
    "concept_reference_url": "/orgs/WHO/sources/ICD-10/concepts/A15.1/",
    "url": "/orgs/OCL/collections/Community-MCH/concepts/123/",
    "collection_url": "/orgs/OCL/collections/Community-MCH/",
    "collection": "Community-MCH",
    "collection_owner": "OCL",
    "collection_owner_type": "Organization",

    "created_on": "2008-01-14T04:33:35Z",
    "created_by": "johndoe",
    "updated_on": "2008-02-18T09:10:16Z",
    "updated_by": "johndoe"
}
```
* Get a single concept from a collection
```
Request: GET /orgs/:org/collections/:collection/concepts/:concept_reference_id/
Status: 200 OK
```
```JSON
{
    "concept_reference_id": "123",
    "concept_reference_url": "/orgs/WHO/sources/ICD-10/concepts/A15.1/",
    "url": "/orgs/OCL/collections/Community-MCH/concepts/123/",
    "collection_url": "/orgs/OCL/collections/Community-MCH/",
    "collection": "Community-MCH",
    "collection_owner": "OCL",
    "collection_owner_type": "Organization",

    "type": "Concept",
    "uuid": "8d492ee0-c2cc-11de-8d13-0010c6dffd0f",
    "id": "A15.1",

    "concept_class": "Diagnosis",
    "datatype": "None",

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
            "from_concept_url": "/orgs/WHO/sources/ICD-10/concepts/A15.1/",
            "to_concept_url": "/orgs/WHO/sources/ICPC-2/concepts/A73/",
            "url": "/orgs/WHO/sources/ICD-10/concepts/A15.1/mappings/8d492ee0-c2cc-11de-8d13-0010c6dffd0f",
        }
    ],

    "source": "ICD-10",
    "owner": "WHO",
    "owner_type": "Organization",

    "is_latest_concept_version": "true",
    "version": "abc345jf9fj",
    "previous_version": "10393930df3",
    "root_version": "193nf3nkf939r",

    "version_url": "/orgs/WHO/sources/ICD-10/concepts/A15.1/abc345jf9fj/",
    "source_url": "/orgs/WHO/sources/ICD-10/",
    "owner_url": "/orgs/WHO/",
    "mappings_url": "/orgs/WHO/sources/ICD-10/concepts/A15.1/mappings/",

    "versions": 9,
    "collections": 2,

    "created_on": "2008-01-14T04:33:35Z",
    "created_by": "johndoe",
    "updated_on": "2008-02-18T09:10:16Z",
    "updated_by": "johndoe"
}
```



## Add concept reference to a collection
* Add a new concept reference to a collection
```
POST /user/collections/:collection/concepts/
POST /users/:user/collections/:collection/concepts/
POST /orgs/:org/collections/:collection/concepts/
```
* If "concept_reference_id" is not included, it is automatically set using the ID of the concept from its source. Note that "concept_reference_id" must be unique within the specified collection. An error will occur if the concept_reference_id is not unique.
* Input
    * **concept_reference_id** (optional) string - Identifier for the concept reference within the collection. Value must be unique within the collection. This value is automatically set using the concept ID from the source if it is not included.
    * **concept_reference_url** (required) string - URL of the 
    * **extras** (optional) - JSON dictionary of additional name-value pairs for the resource
```JSON
{
    "concept_reference_id": "123",
    "concept_reference_url": "/orgs/WHO/sources/ICD-10/concepts/A15.1/"
}
```

### Response
```
Status: 201 Created
Location: http://api.openconceptlab.com/orgs/OCL/collections/Community-MCH/concepts/123/
```
```JSON
{
    "concept_reference_id": "123",
    "concept_reference_url": "/orgs/WHO/sources/ICD-10/concepts/A15.1",
    "url": "/orgs/OCL/collections/Community-MCH/concepts/123/",
    "collection_url": "/orgs/OCL/collections/Community-MCH/",
    "collection": "Community-MCH",
    "collection_owner": "OCL",
    "collection_owner_type": "Organization",

    "created_on": "2008-01-14T04:33:35Z",
    "created_by": "johndoe",
    "updated_on": "2008-02-18T09:10:16Z",
    "updated_by": "johndoe"
}
```



## Remove concept reference from a collection
* Remove a concept reference from a collection by "concept_reference_id"
```
DELETE /user/collections/:collection/concepts/:concept_reference_id/
DELETE /users/:user/collections/:collection/concepts/:concept_reference_id/
DELETE /orgs/:org/collections/:collection/concepts/:concept_reference_id/
```

### Response
* Status: 204 No Content



## Get the latest version information for a collection
* Get the latest **released** version of the authenticated user's collection
```
GET /user/collections/:collection/latest/
```
* Get the latest **released** version of a user's collection
```
GET /users/:user/collections/:collection/latest/
```
* Get the latest **released** version of an organization's collection
```
GET /orgs/:org/collections/:collection/latest/
```

### Response
* Status: 200 OK
```JSON
{
    "type": "Version",
    "id": "1.4",
    "released": "true",
    "description": "Released a new iteration",

    "url": "/orgs/OCL/collections/Community-MCH/1.4/",
    "collection_url": "/orgs/OCL/collections/Community-MCH/",
    "parent_version_url": "/orgs/OCL/collections/Community-MCH/1.0/",
    "previous_version_url": "/orgs/OCL/collections/Community-MCH/1.3/",
    "root_version_url": "/orgs/OCL/collections/Community-MCH/1.0/",

    "created_on": "2008-01-14T04:33:35Z",
    "created_by": "johndoe",
    "updated_on": "2010-02-14T04:33:35Z",
    "updated_by": "johndoe"
}
```



## Get specific version information for a collection
* Get a specific version of the authenticated user's collection
```
GET /user/collections/:collection/versions/:version/
```
* Get a specific version of a user's collection
```
GET /users/:user/collections/:collection/versions/:version/
```
* Get a specific version of an organization's collection
```
GET /orgs/:org/collections/:collection/versions/:version/
```

### Response
* Status: 200 OK
```JSON
{
    "type": "Version",
    "id": "1.2",
    "released": "false",
    "description": "Released a new iteration",

    "url": "/orgs/OCL/collections/Community-MCH/1.2/",
    "collection_url": "/orgs/OCL/collections/Community-MCH/",
    "parent_version_url": "/orgs/OCL/collections/Community-MCH/1.0/",
    "previous_version_url": "/orgs/OCL/collections/Community-MCH/1.1/",
    "root_version_url": "/orgs/OCL/collections/Community-MCH/1.0/",

    "created_on": "2008-01-14T04:33:35Z",
    "created_by": "johndoe",
    "updated_on": "2010-02-14T04:33:35Z",
    "updated_by": "johndoe"
}
```



## List children of a collection version
* Get the children of a specific version of the authenticated user's collection
```
GET /user/collections/:collection/versions/:version/children/
```
* Get the children of a specific version of a user's collection
```
GET /users/:user/collections/:collection/versions/:version/children/
```
* Get the children of a specific version of an organization's collection
```
GET /orgs/:org/collections/:collection/versions/:version/children/
```

### Example
```
GET /orgs/OCL/collections/Community-MCH/1.0/children/
```

### Response
* Status: 200 OK
```JSON
[
    {
        "id": "1.1",
        "released": "false",
        "url": "/orgs/OCL/collections/Community-MCH/1.1/"
    },
    {
        "id": "1.2",
        "released": "false",
        "url": "/orgs/OCL/collections/Community-MCH/1.2/"
    }
]
```



## List all versions of a collection
* List all versions of a collection owned by the authenticated user
```
GET /user/collections/:collection/versions/
```
* List all versions of a collection owned by a user
```
GET /users/:user/collections/:collection/versions/
```
* List all versions of a collection owned by an organization
```
GET /orgs/:org/collections/:collection/versions/
```

### Response
* Status: 200 OK
```JSON
[
    {
        "id": "1.1",
        "released": "false",
        "url": "/orgs/OCL/collections/Community-MCH/1.1/"
    }
]
```



## Create new version of a collection
* Create new version of a collection owned by the authenticated user
```
POST /user/collections/:collection/versions/
```
* Create new version of a collection owned by a user
```
POST /users/:user/collections/:collection/versions/
```
* Create new version of a collection owned by an organization
```
POST /orgs/:org/collections/:collection/versions/
```
* Note that "id" cannot be changed after a version is created
* Inputs
    * **id** (required) string
    * **released** (optional) string - "true" or "false"
    * **description** (optional) string
    * **previous_version** (optional) string
    * **parent_version** (optional) string
```JSON
{
    "id": "1.5",
    "released": "false",
    "description": "new version",
    "previous_version": "1.4",
    "parent_version": "1.0"
}
```

### Response
* Status: 201 Created
* Location: http://api.openconceptlab.com/OCL/collections/Community-MCH/2.5/
```JSON
{
    "type": "Version",
    "id": "1.5",
    "released": "false",
    "description": "new version",

    "url": "/orgs/OCL/collections/Community-MCH/1.5/",
    "collection_url": "/orgs/OCL/collections/Community-MCH/",
    "parent_version_url": "/orgs/OCL/collections/Community-MCH/1.0/",
    "previous_version_url": "/orgs/OCL/collections/Community-MCH/1.4/",
    "root_version_url": "/orgs/OCL/collections/Community-MCH/1.0/",

    "created_on": "2008-01-14T04:33:35Z",
    "created_by": "johndoe",
    "updated_on": "2008-01-14T04:33:35Z",
    "updated_by": "johndoe"
}
```



## Edit a version of a collection
* Edit a version of a collection owned by the authenticated user
```
POST /user/collections/:collection/versions/:version/
```
* Edit a version of a collection owned by a user
```
POST /users/:user/collections/:collection/versions/:version/
```
* Edit a version of a collection owned by an organization
```
POST /orgs/:org/collections/:collection/versions/:version/
```
* Note that "id" cannot be changed after a version is created
* Inputs
    * **released** (optional) string - "true" or "false"
    * **description** (optional) string
    * **previous_version** (optional) string
    * **parent_version** (optional) string
```JSON
{
    "released": "true",
    "description": "updated version description",
    "previous_version": "1.4",
    "parent_version": "1.0"
}
```

### Response
* Status: 200 OK
```JSON
{
    "type": "Version",
    "id": "1.5",
    "released": "false",
    "description": "new version",

    "url": "/orgs/OCL/collections/Community-MCH/1.5/",
    "collection_url": "/orgs/OCL/collections/Community-MCH/",
    "parent_version_url": "/orgs/OCL/collections/Community-MCH/1.0/",
    "previous_version_url": "/orgs/OCL/collections/Community-MCH/1.4/",
    "root_version_url": "/orgs/OCL/collections/Community-MCH/1.0/",

    "created_on": "2008-01-14T04:33:35Z",
    "created_by": "johndoe",
    "updated_on": "2008-01-14T04:33:35Z",
    "updated_by": "johndoe"
}
```



## Deactivate a version of a collection
* Deactivate a version of collection owned by the authenticated user
```
DELETE /user/collections/:collection/versions/:version/
```
* Deactivate a version of collection owned by a user
```
DELETE /users/:user/collections/:collection/versions/:version/
```
* Deactivate a version of collection owned by an organization
```
DELETE /orgs/:org/collections/:collection/versions/:version/
```
* A deactivated version can no longer be accessed
* Note that authentication information for a user with administrative access to the collection must be passed with the request. E.g. `curl -u "username" "/users/johndoe/"`

### Response
* Status: 204 No Content



## Proposed Search and Filter Behavior
* Text Search (e.g. `q=criteria`) - NOTE: Plus-sign (+) indicates relative relevancy weight of the term
    * collection.name (++++), collection.full_name (+++), collection.description (+)
* Facets
    * **locale** - collection.supported_locales
    * **sourceType** - collection.source_type
    * **owner** - collection.owner
    * **ownerType** - collection.owner_type
* Filters
    * ??
* Sort
    * **bestMatch** (default) - see search fields above
    * **name** (Asc/Desc) - collection.name
    * **lastUpdate** (Asc/Desc) - collection.updated_on



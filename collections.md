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

**Collection Versions**
* [Get the latest version of a collection](collections#get-the-latest-version-of-a-collection)
* [Get single version of a collection](collections#get-single-version-of-a-collection)
* [List children of a collection version](collections#list-children-of-a-collection-version)
* [Create new version of a collection](collections#create-new-version-of-a-collection)
* [Edit a version of a collection](collections#edit-a-version-of-a-collection)
* [Deactivate a version of a collection](collections#deactivate-a-version-of-a collection)

**Concept References - DRAFT **
* [List concepts in a collection](collections#list-concepts-in-a-collection)
* [Get single concept from a collection](collections#get-single-concept-from-a-collection)
* [Add concept reference to a collection](collections#add-concept-reference-to-a-collection)
* [Remove concept reference from a collection](collections#remove-concept-reference-from-a-collection)




## Overview
The API exposes a representation of `collections`, which are versioned containers of references to `concepts` and `mappings`. Note that `sources` are used to actually author `concepts` and `mappings`, whereas `collections` are used to organize existing `concepts` and `mappings` into useful logical groupings, such as a diabetes value set or a Community Maternal-Child Starter Set. Collections reference concepts and mappings by combining one or more expressions that return concepts and mappings. Some expressions are processed dynamically, meaning that the contents of a collection may change automatically.


### Expressions 
* Collections may contain any number of expressions that return concepts or mappings. Expressions follow the REST API syntax. For example:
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
        * All public direct mappings for a concept: `/mappings/?fromConcept=:concept`
* Parameters or filters may be included to filter the results. For example:
    * All public concepts matching search criteria: `/concepts/?q=malaria`
    * All concepts from a single source matching search criteria: `/orgs/CIEL/sources/CIEL/concepts/?class=Drug`

### Versioning of collections
* The current state of a collection's metadata and all of its referenced resources is referred to as the `head`. All changes to a collection's metadata or references are made to the `head`, and prior collection versions are not affected. The collection `head` is used when no collection version is otherwise specified in a request. For example, `GET /user/collections/MyCollection/` will retrieve the `head` whereas `GET /user/collections/MyCollection/v1.0/` will retrieve the collection version with an ID of "v1.0".
* At any  time, the current state of a collection may be saved by creating a new collection version (e.g. POST /orgs/:org/collections/:collection/versions/). Metadata and resource references from a specific version of a collection may be retrieved by explicitly stating a version number (e.g. GET /orgs/:org/collections/:collection/:version/ or GET /orgs/:org/collections/:collection/:version/concepts/).

### Implementation Considerations
* Collections may contain concepts that share the same code, which means that the only way to ensure unique identification of a concept within a collection is to also specify its owner and source or to assign a new ID that is used only within the collection. Assigning collection-specific IDs introduces a host of new problems and should be avoided.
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


### Future Considerations
* Collections should support multi-lingual names and descriptions in the future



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
* Parameters - NONE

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
* List public collections owned by an organization - Note private collections owned by the organization should only be returned for users that are members of the organization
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
* Create new collection owned by the specified organization - Note that authenticated user must be an administrator of the organization
```
POST /orgs/:org/collections/
```
* Notes
    * "id" is automatically set based on the value of "short_code" - "id" cannot be modified after the collection has been created
    * The collection "id" must be unique within a specific owner's sources and collections - meaning a collection "id" may be reused by other users and organizations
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

    "versions": 1,

    "created_on": "2008-01-14T04:33:35Z",
    "created_by": "johndoe",
    "updated_on": "2008-01-14T04:33:35Z",
    "updated_by": "johndoe"
}
```



## Edit collection
* Partial update of a collection owned by the authenticated user
```
POST /user/collections/:collection/
```
* Partial update of a collection owned by an organization - Note that authenticated user must have administrative access to the collection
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
* Deactivate the specified collection owned by an organization - the authenticated user must have administrative privileges for the collection
```
DELETE /orgs/:org/collections/:collection/
```
* Notes
    * This only **deactivates** the collection using an internal flag. This effectively hides the organization and any data or metadata it owns, but does not delete it from the system.
    * Authentication information for a user with administrative access to the collection must be passed with the request. E.g. `curl -u "username" "/users/johndoe/"`

### Response
* Status: 204 No Content



## Get the latest released version of a collection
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
    "type": "Collection Version",
    "id": "1.4",
    "external_id": "",
    "released": "true",
    "description": "Released a new iteration",

    "url": "/orgs/OCL/collections/Community-MCH/1.4/",
    "collection_url": "/orgs/OCL/collections/Community-MCH/",
    "previous_version_url": "/orgs/OCL/collections/Community-MCH/1.3/",
    "root_version_url": "/orgs/OCL/collections/Community-MCH/head/",

    "extras": {},

    "created_on": "2008-01-14T04:33:35Z",
    "created_by": "johndoe",
    "updated_on": "2010-02-14T04:33:35Z",
    "updated_by": "johndoe",

    "collection": {
        # Copy of collection metadata saved here at the time of collection version creation
    }
}
```



## Get single version of a collection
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
    "type": "Collection Version",
    "id": "1.2",
    "external_id": "",
    "released": "false",
    "description": "Released a new iteration",

    "url": "/orgs/OCL/collections/Community-MCH/1.2/",
    "collection_url": "/orgs/OCL/collections/Community-MCH/",
    "previous_version_url": "/orgs/OCL/collections/Community-MCH/1.1/",
    "root_version_url": "/orgs/OCL/collections/Community-MCH/head/",

    "extras": {},

    "created_on": "2008-01-14T04:33:35Z",
    "created_by": "johndoe",
    "updated_on": "2010-02-14T04:33:35Z",
    "updated_by": "johndoe",

    "collection": {
        # Copy of collection metadata saved here at the time of collection version creation
    }
}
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
* Notes 
    * "id" cannot be changed after a collection version is created
    * "previous_version_url" and "root_version_url" are set automatically by the API
* Inputs
    * **id** (required) string
    * **released** (optional) string - "true" or "false"
    * **description** (optional) string
    * **external_id** (optional) string
    * **extras** (optional) JSON dictionary
```JSON
{
    "id": "1.5",
    "released": "false",
    "description": "new version"
}
```

### Response
* Status: 201 Created
* Location: http://api.openconceptlab.com/OCL/collections/Community-MCH/2.5/
```JSON
{
    "type": "Collection Version",
    "id": "1.5",
    "external_id": "",
    "released": "false",
    "description": "new version",

    "url": "/orgs/OCL/collections/Community-MCH/1.5/",
    "collection_url": "/orgs/OCL/collections/Community-MCH/",
    "previous_version_url": "/orgs/OCL/collections/Community-MCH/1.4/",
    "root_version_url": "/orgs/OCL/collections/Community-MCH/head/",

    "extras": {},

    "created_on": "2008-01-14T04:33:35Z",
    "created_by": "johndoe",
    "updated_on": "2008-01-14T04:33:35Z",
    "updated_by": "johndoe",

    "collection": {
        # Copy of collection metadata saved here at the time of collection version creation
    }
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
    * **external_id** (optional) string
    * **extras** (optional) JSON dictionary
```JSON
{
    "released": "true",
    "description": "updated version description"
}
```

### Response
* Status: 200 OK
```JSON
{
    "type": "Collection Version",
    "id": "1.5",
    "external_id": "",
    "released": "false",
    "description": "new version",

    "url": "/orgs/OCL/collections/Community-MCH/1.5/",
    "collection_url": "/orgs/OCL/collections/Community-MCH/",
    "parent_version_url": "/orgs/OCL/collections/Community-MCH/1.0/",
    "previous_version_url": "/orgs/OCL/collections/Community-MCH/1.4/",
    "root_version_url": "/orgs/OCL/collections/Community-MCH/1.0/",

    "extras": {},

    "created_on": "2008-01-14T04:33:35Z",
    "created_by": "johndoe",
    "updated_on": "2008-01-14T04:33:35Z",
    "updated_by": "johndoe",

    "collection": {
        # Copy of collection metadata saved here at the time of collection version creation
    }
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
* Notes
    * A deactivated version can no longer be accessed
    * Authentication information for a user with administrative access to the collection must be passed with the request. E.g. `curl -u "username" "/users/johndoe/"`

### Response
* Status: 204 No Content



## Get single concept from a collection
* Get a single concept from a collection, where an optional `:collectionVersion` is "latest" or a collection version ID.
```
GET /orgs/:org/collections/:collection/[:collectionVersion/]concepts/:concept/
GET /users/:user/collections/:collection/[:collectionVersion/]concepts/:concept/
GET /user/collections/:collection/[:collectionVersion/]concepts/:concept/
```
* Notes
    * The results are identical to fetching a concept directly from a source (i.e. GET /user/sources/MySource/concepts/123/), with the exception that additional metadata are added that point back to the collection from which it is referenced (e.g. concept_reference_url, collection_url, collection, collection_owner, collection_owner_type).
    * `:concept` is of the form `concept_id` (e.g. "A15.1") or `owner:source[sourceVersion]:concept_id` (e.g. "WHO:ICD-10:A15.1"). The simple form may only be used if the concept ID is unique within the collection, otherwise it results in an error.
    * The version of the concept returned is determined by the expression that added this concept to the collection

### Example Request
* Get a single concept from a collection with a simple concept ID
```
GET /orgs/OCL/collections/Community-MCH/concepts/1234/
```
* Get a single concept from a collection with a fully specified concept ID
```
GET /orgs/OCL/collections/Community-MCH/concepts/CIEL:CIEL:1234/
```

### Response
* Get a single concept from a collection
```
Request: GET /orgs/OCL/collections/Community-MCH/concepts/WHO:ICD-10:A15.1/
Status: 200 OK
```
```JSON
{
    "concept_reference_url": "/orgs/OCL/collections/Community-MCH/concepts/WHO:ICD-10:A15.1/",
    "collection_url": "/orgs/OCL/collections/Community-MCH/",
    "collection": "Community-MCH",
    "collection_owner": "OCL",
    "collection_owner_type": "Organization",

    "type": "Concept",
    "uuid": "8d492ee0-c2cc-11de-8d13-0010c6dffd0f",
    "id": "A15.1",
    "external_id": "19jf93jf9j39fii399du9393",

    "concept_class": "Diagnosis",
    "datatype": "None",
    "retired": false,

    "display_name": "Tuberculosis of lung, confirmed by culture only",
    "display_locale": "en",

    "names": [
        {
            "type": "ConceptName",
            "uuid": "akdiejf93jf939f9",
            "external_id": "1fddfenkcineh9",
            "name": "Tuberculosis of lung, confirmed by culture only",
            "locale": "en",
            "locale_preferred": "true",
            "name_type": None
        },
        {
            "type": "ConceptName",
            "uuid": "90jmcna4-lkdhf78",
            "external_id": "12345677",
            "name": "Tuberculose pulmonaire, confirmée par culture seulement",
            "locale": "fr",
            "locale_preferred": "true",
            "name_type": None
        }
    ],
    "descriptions": [
        {
            "type": "ConceptDescription",
            "uuid": "aY873Hbmkdi09jeh",
            "external_id": "abcdefghijklmnopqrstuvwxyz",
            "description": "Tuberculous bronchiectasis, fibrosis of lung, pneumonia, pneumothorax, confirmed by sputum microscopy with culture only",
            "locale": "en",
            "locale_preferred": "true",
            "description_type": None
        }
    ],
    "mappings": [
        {
            "type": "Mapping",
            "uuid": "8jf8j-39fnnkdked",
            "external_id": "a9d93ffjjen9dnfekd9",
            "retired": "false",

            "map_type": "Same As",

            "from_source_owner": "WHO",
            "from_source_owner_type": "Organization",
            "from_source_name": "ICD-10-2010",
            "from_concept_code": "A15.1",
            "from_concept_code": "Tuberculosis of lung, confirmed by culture only",
            "from_source_url": "/orgs/WHO/sources/ICD-10-2010/",
            "from_concept_url": "/orgs/WHO/sources/ICD-10-2010/concepts/A15.1/",

            "to_source_owner": "IHTSDO",
            "to_source_owner_type": "Organization",
            "to_source_name": "SNOMED",
            "to_concept_code": "154283005",
            "to_concept_name": "Pulmonary Tuberculosis",
            "to_source_url": "/orgs/IHTSDO/sources/SNOMED/",

            "source": "ICD-10-2010",
            "owner": "WHO",
            "owner_type": "Organization",

            "url": "/orgs/WHO/sources/ICD-10-2010/mappings/8jf8j-39fnnkdked/",

            "created_on": "2008-01-14T04:33:35Z",
            "created_by": "johndoe",
            "updated_on": "2008-02-18T09:10:16Z",
            "updated_by": "johndoe"
        }
    ],

    "extras": {
        "parent": "A15"
    },

    "source": "ICD-10",
    "owner": "WHO",
    "owner_type": "Organization",

    "version": "abc345jf9fj",

    "url": "/orgs/WHO/sources/ICD-10-2010/concepts/A15.1/",
    "version_url": "/orgs/WHO/sources/ICD-10-2010/concepts/A15.1/abc345jf9fj/",
    "source_url": "/orgs/WHO/sources/ICD-10-2010/",
    "owner_url": "/orgs/WHO/",
    "mappings_url": "/orgs/WHO/sources/ICD-10-2010/concepts/A15.1/mappings/",
    "extras_url": "/orgs/WHO/sources/ICD-10-2010/concepts/A15.1/extras/",

    "versions": 9,

    "created_on": "2008-01-14T04:33:35Z",
    "created_by": "johndoe",
    "updated_on": "2008-02-18T09:10:16Z",
    "updated_by": "johndoe"
}
```



## List concepts referenced in a collection
* List concepts referenced at the `head` a collection, where an optional `:collectionVersion` is "latest" or a collection version ID
```
GET /orgs/:org/collections/:collection/[:collectionVersion/]concepts/
GET /users/:user/collections/:collection/[:collectionVersion/]concepts/
GET /user/collections/:collection/[:collectionVersion/]concepts/
```
* Parameters
    * **verbose** (optional) string - default is false; set to true to return full concept details instead of the summary
    * **q** (optional) string - Search criteria
    * **sortAsc/sortDesc** (optional) string - sort results according to one of the following attributes: "bestMatch" (deafult), "lastUpdate", "name"
    * **conceptClass** (optional) string - filter results to those within a particular concept class, e.g. "laboratory procedure"
    * **datatype** (optional) string
    * **locale** (optional) string - filter results to those with a name for the given locale, e.g. "en", "fr"
    * **includeRetired** (optional) integer - 1 or 0, default 0
    * **mapcode (optional) string - e.g. IHTSDO:SNOMED-CT:123455
    * **includeMappings** (optional) string - default is "false" (even if "verbose" is set to "true"); set to "true" to return direct mappings contained in this collection
    * **includeInverseMappings** (optional) string - default is "false" (even if "verbose" is set to "true"); set to "true" to return inverse mappings contained in this collection
* Notes
    * The results are identical to listing concepts directly from a source (i.e. GET /user/sources/MySource/concepts/), with the exception that additional metadata are added that point back to the collection from which they are referenced (e.g. concept_reference_url).
    * If verbose is set to true, results are the same as fetching a single concept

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
Request: GET /orgs/CIEL/collections/StarterSet/concepts/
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
        "url": "/orgs/WHO/sources/ICD-10/concepts/A15.1/",
        "version_url": "/orgs/WHO/sources/ICD-10/concepts/A15.1/abc345jf9fj/",
        "concept_reference_url": "/orgs/CIEL/collections/StarterSet/concepts/WHO:ICD-10:A15.1"
    }
]
```







# Documentation below is out of date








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



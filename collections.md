## Table of Contents
**Overview**
* [Overview](collections#overview)

**Collections**
* [Get a single collection](collections#get-a-single-collection)
* [List all collections for a specific user or organization](collections#list-all-collections-for-a-specific-user-or-organization)
* [List all public collections](collections#list-all-public-collections)
* [Create collection](collections#create-collection)
* [Edit collection](collections#edit-collection)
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
The API exposes a representation of `collections` which are versioned containers of references to concepts from one or more sources. These are used to organize existing concepts into useful groupings (e.g. Community Maternal-Child Health Concepts). Use `sources` to create/edit concepts.

### Notes
* Collections only contain *references* to concepts, meaning that the concepts themselves exist within `sources`. Concepts can be referenced in one of three ways:
    * Latest version of a concept: `/orgs/:org/source/:source/concepts/:concept`
    * Concept from a specific source version: `/orgs/:org/source/:source/:sourceVersion/concepts/:concept`
    * Specific concept version: `/orgs/:org/source/:source/concepts/:concept/:conceptVersion`
* Concepts retrieved from a collection are the same as if the were retrieved directly from the source, with the following exceptions:
    * "url" refers to the location of the concept in the collection
    * "concept_reference_url" refers to the original location of the concept
    * "collection_url" refers to the location of the parent collection
    * "concept_reference_id" is the identifier used for the concept within the collection - this value must be unique within the collection
    * "id" refers to the concept identifier within the source and remains unchanged

### Versioning of collections
* The current state of a collection's metadata and all of its referenced concepts may be saved by creating a new collection version (e.g. POST /orgs/:org/collections/:collection/version/). Metadata and concept references from a prior version of a collection may be retrieved by explicitly stating a version number (e.g. GET /orgs/:org/collections/:collection/:version/ or GET /orgs/:org/collections/:collection/:version/concepts/)
* The most recent state of a collection's metadata and concept references are used when no collection version is stated.

### Considerations
* Would it be better to store concept references like this?
```JSON
{
    "type": "ConceptReference",
    "concept_reference_id": "1929",
    "concept_reference_url": "http://...",
    "extras": [],
    "concept": {
        # Include full concept details here
    }
}
```
* Concept IDs in a collection are not guaranteed to be unique because they are being pulled from multiple sources -- therefore, each concept should be given an ID that is specific to the collection, which can default to the ID from its source
* Not sure if versions should be able to be edited other than descriptions - there are probably big implications of changing the version tree
* I stubbed "released" into the versions, but haven't thought through how that works yet
* "collectionType" ??
* multi-lingual support for collection names and descriptions?
* Need to support "released" versions same as for sources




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
* Status: 200 OK
```JSON
{
    "type": "Collection",
    "uuid": "8d492ee0-c2cc-11de-8d13-0010c6dffd0f",
    "id": "Community-MCH",

    "short_code": "Community-MCH",
    "name": "Community-MCH Core Dataset",
    "full_name": "Community Maternal-Child Health Core Dataset",
    "collection_type": "Core Dataset",
    "public_access": "View",
    "supported_locales": "en,es",
    "website": "",
    "description": "",

    "extras": {},

    "owner": "MCL",
    "owner_type": "Organization",
    "owner_url": "https://api.openconceptlab.org/v1/orgs/MCL/",

    "url": "https://www.openconceptlab.org/v1/orgs/MCL/collections/Community-MCH/",
    "versions_url": "https://www.openconceptlab.org/v1/orgs/MCL/collections/Community-MCH/versions/",
    "concepts_url": "https://www.openconceptlab.org/v1/orgs/MCL/collections/Community-MCH/concepts/",

    "versions": 4,
    "active_concepts": 92,
    "stars": 17,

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
    * **sortAsc/sortDesc** (optional) string - Sort the results along one of these fields: "name", "last_update" (default), "num_stars"
    * **collection_type** (optional) string - Filter results down to a particular collection type, e.g. "dictionary", "reference"
    * **language** (optional) string - Filter results down to the ones that include a particular language in their supported locales, e.g. "en", "fr".


### Response
Status: 200 OK
```JSON
[
    {
        "id": "Community-MCH",
        "name": "Community-MCH Core Dataset",
        "url": "https://api.openconceptlab.org/v1/orgs/MCL/collections/Community-MCH/",
        "owner": "MCL",
        "owner_type": "Organization",
        "owner_url": "https://api.openconceptlab.org/v1/orgs/MCL/"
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
    * **sortAsc/sortDesc** (optional) string - Sort the results along one of these fields: "name", "last_update" (default), "num_stars"
    * **collection_type** (optional) string - Filter results down to a particular collection type, e.g. "dictionary", "reference"
    * **language** (optional) string - Filter results down to the ones that include a particular language in their supported locales, e.g. "en", "fr".


### Response
* Status: 200 OK
```JSON
[
    {
        "id": "Community-MCH",
        "name": "Community-MCH Core Dataset",
        "url": "https://api.openconceptlab.org/v1/orgs/MCL/collections/Community-MCH/",
        "owner": "MCL",
        "owner_type": "Organization",
        "owner_url": "https://api.openconceptlab.org/v1/orgs/MCL/"
    }
]
```



## Create collection
* Create new collection owned by the authenticated user
```
POST /user/collections/
```
* Create new collection owned by the specified organization - Note that authenticated user must have admin access to the organization
```
POST /orgs/:org/collections/
```
* "id" is automatically set based on the value of "shortCode" - "id" cannot be modified after the collection has been created
* Input
    * **name** (required) string - Commonly used name for the collection
    * **short_code** (required) string - short version of the collection name (usually an acronym e.g. Community-MCH) used to identify the collection in the URL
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
* Location: https://api.openconceptlab.org/v1/MCL/collections/Community-MCH/
```JSON
{
    "type": "Collection",
    "uuid": "8d492ee0-c2cc-11de-8d13-0010c6dffd0f",
    "id": "Community-MCH",

    "short_code": "Community-MCH",
    "name": "Community-MCH Core Dataset",
    "full_name": "Community Maternal-Child Health Core Dataset",
    "collection_type": "Core Dataset",
    "public_access": "View",
    "supported_locales": "en,es",
    "website": "",
    "description": "",

    "extras": {},

    "owner": "MCL",
    "owner_type": "Organization",
    "owner_url": "https://api.openconceptlab.org/v1/orgs/MCL/",

    "url": "https://www.openconceptlab.org/v1/orgs/MCL/collections/Community-MCH/",
    "versions_url": "https://www.openconceptlab.org/v1/orgs/MCL/collections/Community-MCH/versions/",
    "concepts_url": "https://www.openconceptlab.org/v1/orgs/MCL/collections/Community-MCH/concepts/",

    "versions": 0,
    "active_concepts": 0,
    "stars": 0,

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
* Partial update of a collection owned by an organization - Note that authenticated user must have admin access to the organization
```
POST /orgs/:org/collections/:collection/
```
* Note that you cannot change the "id" of the source after it has been created, even if the "shortCode" is modified
* Input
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
* Returns the updated JSON representation of the collection - same as `GET /user/collections/:collection/`



## Deactivate a collection
* Deactivate the specified collection owned by the authenticated user
```
DELETE /user/collections/:collection/
```
* Deactivate the specified collection owned by an organization - the authenticated user must have admin privileges for the organization
```
DELETE /orgs/:org/collections/:collection/
```
* Note that this only **deactivates** the collection using an internal flag. This effectively hides the organization and any data or metadata it owns, but does not delete it from the system.
* Note that authentication information for a user with administrative access to the collection must be passed with the request. E.g. `curl -u "username" "https://api.openconceptlab.org/v1/users/johndoe/"`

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

    "url": "https://api.openconceptlab.org/v1/orgs/MCL/collections/Community-MCH/1.4/",
    "collection_url": "https://api.openconceptlab.org/v1/orgs/MCL/collections/Community-MCH/",
    "parent_version_url": "https://api.openconceptlab.org/v1/orgs/MCL/collections/Community-MCH/1.0/",
    "previous_version_url": "https://api.openconceptlab.org/v1/orgs/MCL/collections/Community-MCH/1.3/",
    "root_version_url": "https://api.openconceptlab.org/v1/orgs/MCL/collections/Community-MCH/1.0/",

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

    "url": "https://api.openconceptlab.org/v1/orgs/MCL/collections/Community-MCH/1.2/",
    "collection_url": "https://api.openconceptlab.org/v1/orgs/MCL/collections/Community-MCH/",
    "parent_version_url": "https://api.openconceptlab.org/v1/orgs/MCL/collections/Community-MCH/1.0/",
    "previous_version_url": "https://api.openconceptlab.org/v1/orgs/MCL/collections/Community-MCH/1.1/",
    "root_version_url": "https://api.openconceptlab.org/v1/orgs/MCL/collections/Community-MCH/1.0/",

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
GET /orgs/MCL/collections/Community-MCH/1.0/children/
```

### Response
* Status: 200 OK
```JSON
[
    {
        "id": "1.1",
        "released": "false",
        "url": "https://api.openconceptlab.org/v1/orgs/MCL/collections/Community-MCH/1.1/"
    },
    {
        "id": "1.2",
        "released": "false",
        "url": "https://api.openconceptlab.org/v1/orgs/MCL/collections/Community-MCH/1.2/"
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
        "url": "https://api.openconceptlab.org/v1/orgs/MCL/collections/Community-MCH/1.1/"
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
* Location: https://api.openconceptlab.org/v1/MCL/collections/Community-MCH/2.5/
```JSON
{
    "type": "Version",
    "id": "1.5",
    "released": "false",
    "description": "new version",

    "url": "https://api.openconceptlab.org/v1/orgs/MCL/collections/Community-MCH/1.5/",
    "collection_url": "https://api.openconceptlab.org/v1/orgs/MCL/collections/Community-MCH/",
    "parent_version_url": "https://api.openconceptlab.org/v1/orgs/MCL/collections/Community-MCH/1.0/",
    "previous_version_url": "https://api.openconceptlab.org/v1/orgs/MCL/collections/Community-MCH/1.4/",
    "root_version_url": "https://api.openconceptlab.org/v1/orgs/MCL/collections/Community-MCH/1.0/",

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

    "url": "https://api.openconceptlab.org/v1/orgs/MCL/collections/Community-MCH/1.5/",
    "collection_url": "https://api.openconceptlab.org/v1/orgs/MCL/collections/Community-MCH/",
    "parent_version_url": "https://api.openconceptlab.org/v1/orgs/MCL/collections/Community-MCH/1.0/",
    "previous_version_url": "https://api.openconceptlab.org/v1/orgs/MCL/collections/Community-MCH/1.4/",
    "root_version_url": "https://api.openconceptlab.org/v1/orgs/MCL/collections/Community-MCH/1.0/",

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
* Note that authentication information for a user with administrative access to the collection must be passed with the request. E.g. `curl -u "username" "https://api.openconceptlab.org/v1/users/johndoe/"`

### Response
* Status: 204 No Content



## List concepts in a collection
* List concepts referenced by the latest version of a collection
```
GET /orgs/:org/collections/:collection/concepts/
GET /users/:user/collections/:collection/concepts/
GET /user/collections/:collection/concepts/
GET /:owner_type/:owner/collections/:collection/concepts/
```
* List concepts referenced by a specific version of a collection
```
GET /orgs/:org/collections/:collection/:version/concepts/
GET /users/:user/collections/:collection/:version/concepts/
GET /user/collections/:collection/:version/concepts/
GET /:owner_type/:owner/collections/:collection/:collectionVersion/concepts/
```
* Parameters
    * **reference** (optional) string - set to "true" to return the concept references instead of the actual concepts; "false" by default
    * **q** (optional) string - Search criteria
    * **class** (optional) string -
    * **datatype** (optional) string
    * **includeRetired** (optional) integer - 1 or 0, default 0
    * (??) **mapcode (optional) string - e.g. IHTSDO:SNOMED-CT:123455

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
        "owner_url": "https://api.openconceptlab.org/orgs/WHO/sources/ICD-10/",
        "display_name": "Tuberculosis of lung, confirmed by culture only",
        "display_locale": "en",
        "version": "abc345jf9fj",
        "is_latest_concept_version": "true",
        "url": "https://api.openconceptlab.org/orgs/WHO/sources/ICD-10/concepts/A15.1/",
        "version_url": "https://api.openconceptlab.org/v1/orgs/WHO/sources/ICD-10/concepts/A15.1/abc345jf9fj/"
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
        "concept_reference_url": "https://api.openconceptlab.org/v1/orgs/WHO/sources/ICD-10/concepts/A15.1/",
        "url": "https://api.openconceptlab.org/v1/orgs/MCL/collections/Community-MCH/concepts/123/",
        "collection_url": "https://api.openconceptlab.org/v1/orgs/MCL/collections/Community-MCH/",
        "collection": "Community-MCH",
        "collection_owner": "MCL",
        "collection_owner_type": "Organization",

        "created_on": "2008-01-14T04:33:35Z",
        "created_by": "johndoe",
        "updated_on": "2008-01-14T04:33:35Z",
        "updated_by": "johndoe"
     },
     {
        "concept_reference_id": "143293",
        "concept_reference_url": "https://api.openconceptlab.org/v1/orgs/CIEL/sources/CIEL/v1.1.12/concepts/143293/",
        "url": "https://api.openconceptlab.org/v1/orgs/MCL/collections/Community-MCH/concepts/143293/",
        "collection_url": "https://api.openconceptlab.org/v1/orgs/MCL/collections/Community-MCH/",
        "collection": "Community-MCH",
        "collection_owner": "MCL",
        "collection_owner_type": "Organization",

        "created_on": "2008-01-14T04:33:35Z",
        "created_by": "johndoe",
        "updated_on": "2008-01-14T04:33:35Z",
        "updated_by": "johndoe"
     },
     {
        "concept_reference_id": "1242",
        "concept_reference_url": "https://api.openconceptlab.org/v1/orgs/RwandaMOH/sources/MaternalHealth/concepts/1242/abc345jf9fj/",
        "url": "https://api.openconceptlab.org/v1/orgs/MCL/collections/Community-MCH/concepts/123/",
        "collection_url": "https://api.openconceptlab.org/v1/orgs/MCL/collections/Community-MCH/",
        "collection": "Community-MCH",
        "collection_owner": "MCL",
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
GET /orgs/MCL/collections/Community-MCH/concepts/1234/
```
* Get the concept reference url for a single concept from a collection
```
GET /orgs/MCL/collections/Community-MCH/concepts/1234/?reference=true
```

### Response
* Get a concept reference url for a single concept from a collection
```
Request: GET /orgs/:org/collections/:collection/concepts/:concept_reference_id/?reference=true
Status: 200 OK
```
```JSON
{
    "concept_reference_id": "123",
    "concept_reference_url": "https://api.openconceptlab.org/v1/orgs/WHO/sources/ICD-10/concepts/A15.1/",
    "url": "https://api.openconceptlab.org/v1/orgs/MCL/collections/Community-MCH/concepts/123/",
    "collection_url": "https://api.openconceptlab.org/v1/orgs/MCL/collections/Community-MCH/",
    "collection": "Community-MCH",
    "collection_owner": "MCL",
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
    "concept_reference_url": "https://api.openconceptlab.org/v1/orgs/WHO/sources/ICD-10/concepts/A15.1/",
    "url": "https://api.openconceptlab.org/v1/orgs/MCL/collections/Community-MCH/concepts/123/",
    "collection_url": "https://api.openconceptlab.org/v1/orgs/MCL/collections/Community-MCH/",
    "collection": "Community-MCH",
    "collection_owner": "MCL",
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
            "from_concept_url": "https://api.openconceptlab.org/v1/orgs/WHO/sources/ICD-10/concepts/A15.1/",
            "to_concept_url": "https://api.openconceptlab.org/v1/orgs/WHO/sources/ICPC-2/concepts/A73/",
            "url": "https://api.openconceptlab.org/v1/orgs/WHO/sources/ICD-10/concepts/A15.1/mappings/8d492ee0-c2cc-11de-8d13-0010c6dffd0f",
        }
    ],

    "source": "ICD-10",
    "owner": "WHO",
    "owner_type": "Organization",

    "is_latest_concept_version": "true",
    "version": "abc345jf9fj",
    "previous_version": "10393930df3",
    "root_version": "193nf3nkf939r",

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
    "concept_reference_url": "https://api.openconceptlab.org/v1/orgs/WHO/sources/ICD-10/concepts/A15.1/"
}
```

### Response
```
Status: 201 Created
Location: https://api.openconceptlab.org/v1/orgs/MCL/collections/Community-MCH/concepts/123.
```
```JSON
{
    "concept_reference_id": "123",
    "concept_reference_url": "https://api.openconceptlab.org/v1/orgs/WHO/sources/ICD-10/concepts/A15.1",
    "url": "https://api.openconceptlab.org/v1/orgs/MCL/collections/Community-MCH/concepts/123/",
    "collection_url": "https://api.openconceptlab.org/v1/orgs/MCL/collections/Community-MCH/",
    "collection": "Community-MCH",
    "collection_owner": "MCL",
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
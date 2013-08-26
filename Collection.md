#### Overview
The API exposes a representation of `collections` which are versioned containers of concepts from one or more soruces. These are used to organize existing concepts into useful groupings (e.g. Community Maternal-Child Health Concepts).



#### Get a single collection
* Get a public collection owned by an user
```
GET /user/collections/:collection
```
* Get a public collection owned by an organization
```
GET /users/:user/collections/:collection
```
* Get a public or private source owned by the authenticated user
```
GET /orgs/:org/collections/:collection
```

##### Response
* Status: 200 OK
```
{
    "type": "Collection",
    "uuid": "8d492ee0-c2cc-11de-8d13-0010c6dffd0f",
    "id": "Community-MCH",

    "shortCode": "Community-MCH",
    "name": "Community-MCH Core Dataset",
    "fullName": "Community Maternal-Child Health Core Dataset",
    "publicAccess": "View",
    "supportedLocales": "en,es",
    "website": "",
    "description": "",

    "owner": "MCL",
    "ownerType": "organization",
    "ownerUrl": "https://api.openconceptlab.org/v1/orgs/MCL",

    "url": "https://www.openconceptlab.org/v1/orgs/MCL/collections/Community-MCH",
    "versionsUrl": "https://www.openconceptlab.org/v1/orgs/MCL/collections/Community-MCH/versions",
    "latestConceptsUrl": "https://www.openconceptlab.org/v1/orgs/MCL/collections/Community-MCH/latest/concepts",

    "versions": 4,
    "activeConcepts": 92,
    "stars": 17,

    "createdOn": "2008-01-14T04:33:35Z",
    "updatedOn": "2008-02-18T09:10:16Z"
}
```



#### List all collections for a specific user or organization
```
GET /user/collections
```
```
GET /users/:user/collections
```
```
GET /orgs/:org/collections
```



#### List all public collections
* Use the `/collections` endpoint to list or search public collections across users and organizations
```
GET /collections
```
* If authenticated, non-public collections to which the user has access will also be returned



#### Create collection
```
POST /user/collections
POST /orgs/:org/collections
```



#### Edit collection
```
GET /user/collections/:collection
GET /orgs/:org/collections/:collection
```



#### Get the latest version of a collection
```
GET /user/collections/:collection/latest
GET /users/:user/collections/:collection/latest
GET /orgs/:org/collections/:collection/latest
```

##### Response
* Status: 200 OK
```JSON
{
    "type": "Version",
    "id": "1.4",
    "description": "Released a new iteration",

    "url": "https://api.openconceptlab.org/v1/orgs/MCL/collections/Community-MCH/1.4",
    "parentVersionUrl": "https://api.openconceptlab.org/v1/orgs/MCL/collections/Community-MCH/1.0",
    "previousVersionUrl": "https://api.openconceptlab.org/v1/orgs/MCL/collections/Community-MCH/1.3",
    "rootVersionUrl": "https://api.openconceptlab.org/v1/orgs/MCL/collections/Community-MCH/1.4"
}
```



#### Get single version of a collection
```
GET /user/collections/:collection/versions/:version
GET /users/:user/collections/:collection/versions/:version
GET /orgs/:org/collections/:collection/versions/:version
```



#### List children of a collection version
```
GET /user/collections/:collection/versions/:version/children
GET /users/:user/collections/:collection/versions/:version/children
GET /orgs/:org/collections/:collection/versions/:version/children
```



#### List all versions of a collection
* List versions of a collection owned by the authenticated user, any user, or an organization
```
GET /user/collections/:collection/versions
GET /users/:user/collections/:collection/versions
GET /orgs/:org/collections/:collection/versions
```



#### Create new version of a collection
```
POST /user/collections/:collection/versions
POST /users/:user/collections/:collection/versions
POST /orgs/:org/collections/:collection/versions
```



#### Edit a version of a collection (???)
```
POST /user/collections/:collection/versions/:version
POST /users/:user/collections/:collection/versions/:version
POST /orgs/:org/collections/:collection/versions/:version
```



#### Deactivate a version of a collection
* Deactivate a version so that it can no longer be accessed
```
DELETE /user/collections/:collection/versions/:version
DELETE /users/:user/collections/:collection/versions/:version
DELETE /orgs/:org/collections/:collection/versions/:version
```



#### Deactivate a collection
* Deactivate the specified collection owned by the authenticated user
```
DELETE /user/collections/:collection
```
* Deactivate the specified collection owned by an organization - the authenticated user must have admin privileges for the organization
```
DELETE /orgs/:org/collections/:collection
```
* Note that this only **deactivates** the collection using an internal flag. This effectively hides the organization and any data or metadata it owns, but does not delete it from the system.



#### Considerations

* Include sort order, annotation, and other metadata, etc. in phase 1 or wait?
* "collectionType" ??
* multi-lingual support for names/descriptions?
* Need to support "released" versions same as for sources



#### Overview
The API exposes a representation of `sources` which are versioned repositories of concepts (e.g. terms, measures, or indicators). Sources are used to create and edit concepts. Examples of sources include an OpenMRS concept dictionary (e.g. CIEL, AMPATH, PIH), reference terminology or codeset (e.g. SNOMED CT, ICD-10), or indicator registry (e.g. WHO Indicator Registry). Custom, user-generated dictionaries are also be supported. OCL aggregates several concept sources e.g from several OpenMRS (OMRS) implementations and several reference terminologies. Each of these are the source of concepts within OCL. For reference terminologies, they are owned by specific persons/organisations that are not necessarily users and can be referred to as an authority. OCL may track the metadata of the various sources with internal versioning.

A `source` is read-only if its concepts are maintained externally to Open Concept Lab, such as ICD-10. For a read-only source, only its metadata (e.g. description, owner, etc.) may be edited on OCL by a user with sufficient privileges. A writeable source is one that is being managed on OCL. Its metadata as well as concepts, classes, datatypes, mappings, maptypes, etc. may all be edited by a user with sufficient privileges.

The public's access to a `source` may be set to `Edit`, `View` or `None`. The concepts of a `source` marked as `Edit` or `View` may be searched and added to collections. A private source is one that is marked as `None`- only user's with explicitly shared access may search or perform actions on the concepts in a private source. In the future, more granular access control may be supported.

Example uses:
* `GET /orgs/WHO/sources/ICD-10 ` - Get an organization's source
* `GET /users/johndoe/sources/my-source ` - Get a user's source
* `GET /user/sources/my-source` - Get the authenticated user's source



#### Get a single source
* Get a public source owned by an user
```
GET /users/:user/sources/:source
```
* Get a public source owned by an organization
```
GET /orgs/:org/sources/:source
```
* Get a public or private source owned by the authenticated user
```
GET /user/sources/:source
```

##### Response
* Status: 200 OK
```JSON
{
    "type": "Source",
    "uuid": "8d492ee0-c2cc-11de-8d13-0010c6dffd0f",
    "id": "ICD-10",

    "shortCode": "ICD-10",
    "name": "ICD-10-WHO",
    "fullName": "International Classification of Diseases v10",
    "sourceType": "dictionary",
    "publicAccess": "View",
    "defaultLocale": "en",
    "supportedLocales": "en,fr",
    "website": "http://www.who.int/classifications/icd/",
    "description": "The International Classification of Diseases (ICD) is the standard diagnostic tool for epidemiology, health management and clinical purposes. This includes the analysis of the general health situation of population groups.",

    "owner": "WHO",
    "ownerType": "organization",
    "ownerUrl": "https://api.openconceptlab.org/v1/orgs/WHO",

    "url": "https://api.openconceptlab.org/v1/orgs/WHO/sources/ICD-10",
    "versionsUrl": "https://api.openconceptlab.org/v1/orgs/WHO/sources/ICD-10/versions",
    "latestConceptsUrl": "https://api.openconceptlab.org/v1/orgs/WHO/sources/ICD-10/latest/concepts",

    "versions": 3,
    "activeConcepts": 15000,
    "stars": 11,

    "createdOn": "2008-01-14T04:33:35Z",
    "updatedOn": "2008-02-18T09:10:16Z"
}
```



#### List all sources for specific user or organization
* List public sources owned by a user
```
GET /users/:user/sources
```
* List public sources owned by an organization 
```
GET /orgs/:org/sources
```
* List public and private sources owend by the authenticated user
```
GET /user/sources
```
* Parameters
    * **q** (optional) string - Search criteria
    * **sourceType** (optional) string - e.g. "dictionary", "reference"

##### Response
Status: 200 OK
```JSON
[
    {
        "id": "ICD-10",
        "name": "ICD-10-WHO",
        "url": "https://api.openconceptlab.org/v1/orgs/WHO/sources/ICD-10"
    }
]
```



#### List all public sources
* Use the `/sources` endpoint to list or search public sources across users and organizations
```
GET /sources
```
* If authenticated, non-public sources to which the user has access will also be returned
* Parameters
    * **q** (optional) string - Search criteria
    * **sourceType** (optional) string - e.g. "dictionary", "reference"

##### Response
* Status: 200 OK
```JSON
[
    {
        "id": "ICD-10",
        "name": "ICD-10-WHO",
        "url": "https://api.openconceptlab.org/v1/orgs/WHO/sources/ICD-10"
    }
]
```



#### Create source
* Create new source owned by the authenticated user
```
POST /user/sources
```
* Create new source owned by the specified organization - Note that authenticated user must have admin access to the organization
```
POST /orgs/:org/sources
```
* "id" is automatically set based on the value of "shortCode" - "id" cannot be modified after the source has been created
* Input
    * **name** (required) string - Commonly used name for the source
    * **shortCode** (required) string - short version of the source name (usually an acronym e.g. ICD-10 or LOINC) used to identify the source in the URL
    * **fullName** (optional) string - fully specified name of the source; automatically set to the value of "name" if blank
    * **sourceType** (optional) string - "dictionary" (default), "reference", "externalDictionary"
    * **publicAccess** (optional) string - "View" (default), "Edit", "None"
    * **defaultLocale** (optional) string - 2-letter code for the default language of the source; default is "en"
    * **supportedLocales** (required) string - comma-separated list of 2-letter language codes supported by the source (e.g. "en,es,sw"); default is "en"
    * **website** (optional) string - website for more information on the source
    * **description** (optional) string - description of the source
```JSON
{
    "name": "LOINC v2",
    "shortCode": "loinc2",
    "fullName": "Logical Observation Identifiers Names and Codes",
    "sourceType": "dictionary",
    "pulicAccess": "View",
    "defaultLocale": "en",
    "supportedLocales": "en",
    "website": "http://loinc.org/",
    "description": "A universal code system for identifying laboratory and clinical observations."
}
```

##### Response
* Status: 201 Created
* Location: https://api.openconceptlab.org/v1/WHO/sources/ICD-10
```JSON
{
    "type": "Source",
    "uuid": "8d492ee0-c2cc-11de-8d13-0010c6dffd0f",
    "id": "ICD-10",

    "shortCode": "ICD-10",
    "name": "ICD-10-WHO",
    "fullName": "International Classification of Diseases v10",
    "sourceType": "dictionary",
    "publicAccess": "View",
    "defaultLocale": "en",
    "supportedLocales": "en,fr",
    "website": "http://www.who.int/classifications/icd/",
    "description": "The International Classification of Diseases (ICD) is the standard diagnostic tool for epidemiology, health management and clinical purposes. This includes the analysis of the general health situation of population groups.",

    "owner": "WHO",
    "ownerType": "organization",
    "ownerUrl": "https://api.openconceptlab.org/v1/orgs/WHO",

    "url": "https://api.openconceptlab.org/v1/orgs/WHO/sources/ICD-10",
    "versionsUrl": "https://api.openconceptlab.org/v1/orgs/WHO/sources/ICD-10/versions",
    "latestConceptsUrl": "https://api.openconceptlab.org/v1/orgs/WHO/sources/ICD-10/latest/concepts",

    "versions": 3,
    "activeConcepts": 15000,
    "stars": 11,

    "createdOn": "2008-01-14T04:33:35Z",
    "updatedOn": "2012-02-18T09:10:16Z"
}
```



#### Edit source
* Partial update of a source owned by the authenticated user
```
POST /user/sources/:source
```
* Partial update of a source owned by an organization - Note that authenticated user must have admin access to the organization
```
POST /orgs/:org/sources/:source
```
* Note that you cannot change the "id" of the source after it has been created, even if the "shortCode" is modified
* Input
    * **name** (optional) string - Commonly used name for the source
    * **shortCode** (optional) string - short version of the source name (usually an acronym e.g. ICD-10 or LOINC) used to identify the source in the URL
    * **fullName** (optional) string - fully specified name of the source; automatically set to the value of "name" if blank
    * **sourceType** (optional) string - "dictionary" (default), "reference", "externalDictionary"
    * **publicAccess** (optional) string - "View" (default), "Edit", "None"
    * **defaultLocale** (optional) string - 2-letter code for the default language of the source; default is "en"
    * **supportedLocales** (optional) string - comma-separated list of 2-letter language codes supported by the source (e.g. "en,es,sw"); default is "en"
    * **website** (optional) string - website for more information on the source
    * **description** (optional) string - description of the source
```JSON
{
    "name": "LOINC v2",
    "shortCode": "loinc2",
    "fullName": "Logical Observation Identifiers Names and Codes",
    "sourceType": "dictionary",
    "pulicAccess": "View",
    "defaultLocale": "en",
    "supportedLocales": "en,es",
    "website": "http://loinc.org/",
    "description": "A universal code system for identifying laboratory and clinical observations."
}
```

##### Response
* Status: 200 OK
* Returns the updated JSON representation of the source - same as `GET /user/sources/:source`



#### Get the latest released version of source
* Get the latest **released** version of the authenticated user's source
```
GET /user/sources/:source/latest
```
* Get the latest **released** version of a user's source
```
GET /users/:user/sources/:source/versions/latest
```
* Get the latest **released** version of an organization's source
```
GET /orgs/:org/sources/:source/versions/latest
```

##### Response
* Status: 200 OK
```JSON
{
    "type": "Version",
    "id": "2.44",
    "description": "50 new codes, etc.",
    "released": "true",

    "url": "https://api.openconceptlab.org/v1/orgs/Regenstrief/sources/loinc2/2.44",
    "sourceUrl": "https://api.openconceptlab.org/v1/orgs/Regenstrief/sources/loinc2",
    "parentVersionUrl": "https://api.openconceptlab.org/v1/orgs/Regenstrief/sources/loinc2/2.0",
    "previousVersionUrl": "https://api.openconceptlab.org/v1/orgs/Regenstrief/sources/loinc2/2.43",
    "rootVersionUrl": "https://api.openconceptlab.org/v1/orgs/Regenstrief/sources/loinc2/1.0",

    "createdOn": "2008-01-14T04:33:35Z",
    "updatedOn": "2010-02-14T04:33:35Z"
}
```



#### Get single version of a source
* Get a specific version of the authenticated user's source
```
GET /user/sources/:source/versions/:version
```
* Get a specific version of a user's source
```
GET /users/:user/sources/:source/versions/:version
```
* Get a specific version of an organization's source
```
GET /orgs/:org/sources/:source/versions/:version
```

##### Response
* Status: 200 OK
```JSON
{
    "type": "Version",
    "id": "2.1",
    "description": "50 new codes, etc.",
    "released": "false",

    "url": "https://api.openconceptlab.org/v1/orgs/Regenstrief/sources/loinc2/2.2",
    "sourceUrl": "https://api.openconceptlab.org/v1/orgs/Regenstrief/sources/loinc2",
    "parentVersionUrl": "https://api.openconceptlab.org/v1/orgs/Regenstrief/sources/loinc2/2.0",
    "previousVersionUrl": "https://api.openconceptlab.org/v1/orgs/Regenstrief/sources/loinc2/2.1",
    "rootVersionUrl": "https://api.openconceptlab.org/v1/orgs/Regenstrief/sources/loinc2/1.0",

    "createdOn": "2008-01-14T04:33:35Z",
    "updatedOn": "2010-02-14T04:33:35Z"
}
```



#### List children of a source version
* Get the children of a specific version of the authenticated user's source
```
GET /user/sources/:source/versions/:version/children
```
* Get the children of a specific version of a user's source
```
GET /users/:user/sources/:source/versions/:version/children
```
* Get the children of a specific version of an organization's source
```
GET /orgs/:org/sources/:source/versions/:version/children
```

##### Example
```JSON
GET /orgs/Regenstrief/sources/loinc2/2.0/children
```

##### Response
* Status: 200 OK
```JSON
[
    {
        "id": "2.1",
        "released": "false",
        "url": "https://api.openconceptlab.org/v1/orgs/Regenstrief/sources/loinc2/2.1"
    },
    {
        "id": "2.2",
        "released": "false",
        "url": "https://api.openconceptlab.org/v1/orgs/Regenstrief/sources/loinc2/2.2"
    }
]



#### List all versions of a source
* List all versions of a source owned by the authenticated user
```
GET /user/sources/:source/versions
```
* List all versions of a source owned by a user
```
GET /users/:user/sources/:source/versions
```
* List all versions of a source owned by an organization
```
GET /orgs/:org/sources/:source/versions
```

##### Response
* Status: 200 OK
```JSON
[
    {
        "id": "2.1",
        "released": "false",
        "url": "https://api.openconceptlab.org/v1/orgs/Regenstrief/sources/loinc2/2.1"
    }
]



#### Create new version of a source
* Create new version of a source owned by the authenticated user
```
POST /user/sources/:source/versions
```
* Create new version of a source owned by a user
```
POST /users/:user/sources/:source/versions
```
* Create new version of a source owned by an organization
```
POST /orgs/:org/sources/:source/versions
```
* Note that "id" cannot be changed after a version is created
* Inputs
    * **id** (required) string
    * **released** (optional) string - "true" or "false"
    * **description** (optional) string
    * **previousVersion** (optional) string
    * **parentVersion** (optional) string
```JSON
{
    "id": "2.45",
    "released": "false",
    "description": "next version",
    "previousVersion": "2.44",
    "parentVersion": "2.0"
}
```

##### Response
* Status: 201 Created
* Location: https://api.openconceptlab.org/v1/Regenstrief/collections/loinc2/2.45
```JSON
{
    "type": "Version",
    "id": "2.45",
    "released": "false",
    "description": "new version",

    "url": "https://api.openconceptlab.org/v1/orgs/Regenstrief/sources/loinc2/2.45",
    "collectionUrl": "https://api.openconceptlab.org/v1/orgs/Regenstrief/sources/loinc2",
    "parentVersionUrl": "https://api.openconceptlab.org/v1/orgs/Regenstrief/sources/loinc2/2.0",
    "previousVersionUrl": "https://api.openconceptlab.org/v1/orgs/Regenstrief/sources/loinc2/2.44",
    "rootVersionUrl": "https://api.openconceptlab.org/v1/orgs/Regenstrief/sources/loinc2/1.0",

    "createdOn": "2008-01-14T04:33:35Z",
    "updatedOn": "2008-01-14T04:33:35Z"
}
```


#### Edit a version of a source
* Edit version of a source owned by the authenticated user
```
POST /user/sources/:source/versions/:version
```
* Edit version of a source owned by a user
```
POST /users/:user/sources/:source/versions/:version
```
* Edit version of a source owned by an organization
```
POST /orgs/:org/sources/:source/versions/:version
```
* Note that "id" cannot be changed after a version is created
* Inputs
    * **released** (optional) string - "true" or "false"
    * **description** (optional) string
    * **previousVersion** (optional) string
    * **parentVersion** (optional) string
```JSON
{
    "released": "true",
    "description": "officially released version",
    "previousVersion": "2.44",
    "parentVersion": "2.0"
}
```

##### Response
* Status: 200 OK
```JSON
{
    "type": "Version",
    "id": "2.45",
    "released": "true",
    "description": "officially released version",

    "url": "https://api.openconceptlab.org/v1/orgs/Regenstrief/sources/loinc2/2.45",
    "collectionUrl": "https://api.openconceptlab.org/v1/orgs/Regenstrief/sources/loinc2",
    "parentVersionUrl": "https://api.openconceptlab.org/v1/orgs/Regenstrief/sources/loinc2/2.0",
    "previousVersionUrl": "https://api.openconceptlab.org/v1/orgs/Regenstrief/sources/loinc2/2.44",
    "rootVersionUrl": "https://api.openconceptlab.org/v1/orgs/Regenstrief/sources/loinc2/1.0",

    "createdOn": "2008-01-14T04:33:35Z",
    "updatedOn": "2008-01-14T04:33:35Z"
}
```



#### Deactivate a version of a source
* Deactivate a version of source owned by the auythenticated user
```
DELETE /user/sources/:source/versions/:version
```
* Deactivate a version of source owned by a user
```
DELETE /users/:user/sources/:source/versions/:version
```
* Deactivate a version of source owned by an organization
```
DELETE /orgs/:org/sources/:source/versions/:version
```
* A deactivated version can no longer be accessed
* Note that authentication information for a user with administrative access to the source must be passed with the request. E.g. `curl -u "username" "https://api.openconceptlab.org/v1/users/johndoe"`

##### Response
* Status: 204 No Content



#### Deactivate a source
* Deactivate the specified source owned by the authenticated user
```
DELETE /user/sources/:source
```
* Deactivate the specified source owned by an organization - the authenticated user must have admin privileges for the organization
```
DELETE /orgs/:org/sources/:source
```
* Note that this only **deactivates** the source using an internal flag. This effectively hides the organization and any data or metadata it owns, but does not delete it from the system.
* Note that authentication information for a user with administrative access to the source must be passed with the request. E.g. `curl -u "username" "https://api.openconceptlab.org/v1/users/johndoe"`

##### Response
* Status: 204 No Content



#### Considerations
* Include multi-language support for the names/descriptions of sources?
* Need the ability to "release" versions, so that the version returned by "latest" is controlled by the authors rather than always pointing to the most recently created version - this would allow the authors to be working on a newer version while keeping a different version live
* Allow editing of the "shortCode" field after creation? If "id" read-only, then it might make sense to force "shortCode" to be read-only as well
* What about a "metrics" sub-resource (e.g. `GET /user/sources/:source/metrics`) that returned additional statistics about a source, such as the breakdown of versions, concepts, class types, data types, etc. See this example from SNOMED:
```JSON
{
    "ontologyMetricsBean": {
        "id": 46896,
        "numberOfAxioms": 0,
        "numberOfClasses": 395036,
        "numberOfIndividuals": 0,
        "numberOfProperties": 41,
        "maximumDepth": 32,
        "maximumNumberOfSiblings": 20010,
        "averageNumberOfSiblings": 1,
        "classesWithOneSubclass": [
            {
                "string": [
                    10026001,
                    10035008,
                    10036009,
                    10042008,
                    10047002,
                    10048007,
                    9901000,
                    9907001,
                    9951005,
                    996007,
                    9970000,
                    997003,
                    9977002,
                    998008,
                    9984005,
                    9994000
                ]
            }
        ],
        "classesWithMoreThanXSubclasses": [
            {
                "entry": [
                    {
                        "string": [
                            91175000,
                            30
                        ]
                    },
                    {
                        "string": [
                            48537004,
                            39
                        ]
                    },
                    {
                        "string": [
                            49130001,
                            30
                        ]
                    },
                    {
                        "string": [
                            118856009,
                            34
                        ]
                    }
                ]
            }
        ],
        "classesWithNoDocumentation": [
            {
                "string": "limitpassed:394352"
            }
        ],
        "classesWithNoAuthor": [
            {
                "string": "limitpassed:395036"
            }
        ],
        "classesWithMoreThanOnePropertyValue": [
            ""
        ]
    }
}
```
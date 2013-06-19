### Overview

The API exposes a representation of a `collection` which is essentially a grouping of concepts for a common purpose eg MCH concepts, Mobile implementers concepts etc. A collection is a set of one or more concepts from any source, optionally including sort order, annotation, and other metadata.

URI : `/rest/v1/collection`

### Core Properties

```
uuid
url
display
displayLocale
retired
properties
auditInfo
resourceVersion

names           # All names for different locales (only one preferred name required)
descriptions    # All descriptions for different locales
collectionType  # Collection type (? not sure what the options will be yet)
owner           # Username of the collection owner
publicAccess    # "Edit", "View", "None"
sharedUsers     # List of usernames and access types - e.g. { [uid]:[accessType={"view"/"edit"}], ... } 
starCount       # Count of stars for this collection

concepts        # List of concept references within this Collection
```

### Representations

The following table summarizes the collection representations returned as default and full REST calls. Annotations and comments are returned on full representations

GET Ref | GET Default | GET Full | POST Create | PUT Update
--- | --- | --- | --- | ---
uuid <br> url <br> display | uuid <br> url <br> display <br> names <br> descriptions <br> owner <br> publicAccess <br> sharedUsers <br> concepts <br> retired <br> isEditable <br> properties <br> links <br> auditInfo  | uuid <br> url <br> display <br> names <br> descriptions <br> owner <br> publicAccess <br> sharedUsers <br> concepts <br> retired <br> isEditable <br> star <br> comments <br> resources <br> properties <br> links <br> auditInfo <br> resourceVersion | **names <br> descriptions <br> owner <br> publicAccess** <br> sharedUsers <br> concepts <br> retired | **names <br> descriptions <br> owner <br> publicAccess** <br> sharedUsers <br> concepts <br> retired

### URIs

URL | Description | Response Code
--- | --- | ---
`GET /rest/v1/collection` | Get/search collections | OK / Success <br> Not Found
`GET /rest/v1/collection/{uuid}` | Fetch the specified collection | OK / Success <br> Not Found
`POST /rest/v1/collection` | Creates a new collection | OK / Success <br> Not Found <br> Duplicate
`PUT /rest/v1/collection/{uuid}` | Updates the collection specified by the uuid | OK / Success <br> Not Found
`DELETE /rest/v1/collection/{uuid}`  | Deletes the collection specified by the uuid | OK / Success <br> Not Found


### Output Samples

```
{
    "__type__": "OclCollection",

    "uuid": "8d492ee0-c2cc-11de-8d13-0010c6dffd0f",
    "url": "http://www.openconceptlab.org/api/rest/v1/collection/8d492ee0-c2cc-11de-8d13-0010c6dffd0f",
    "display": "Community Antenatal Care Rwanda",
    "displayLocale" : "en",
    "retired": false,
    "properties": {
        "hl7Code": "9393",
        "openmrsResourceVersion": "1.8"
    },
    "auditInfo": {
        "creator": "admin",
        "dateCreated": "2005-02-17T00:00:00.000+0300",
        "changedBy": null,
        "dateChanged": null
    },
    "resourceVersion": "0.9",

    "names": [
        { 
            "name": "Community Antenatal Care Rwanda",
            "locale": "en",
            "preferred": true
        }
    ],
    "descriptions": [
        { 
            "description": "Based on the Rwanda RapidSMS program",
            "locale": "en",
            "preferred": true
        }
    ],
    "collectionType": "Collection",
    "owner": "johndoe",
    "publicAccess": "View",
    "sharedUsers": [
        {
            "username": "janedoe",
            "access": "None"
        },
        {
            "username": "racheldoe",
            "access": "Edit"
        }
    ],
    "starCount": "4",

    "concepts": [  
        {
            "uuid": "0010c6dffd0f-c2cc-11de-8d13-0010c6dffd01",
            "url" : "/rest/v1/sources/ciel/concepts/0010c6dffd0f-c2cc-11de-8d13-0010c6dffd01"
        },
        {
            "uuid": "0010c6dffd0f-c2cc-11de-8d13-0010c6dffd02",
            "url" : "/rest/v1/sources/ciel/concepts/0010c6dffd0f-c2cc-11de-8d13-0010c6dffd02"
        }
    ]
}
```

### Normalization across Sources

N/A
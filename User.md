### Overview

The API exposes a representation of an OCL `user`. OCL serves to operationalise terminologies for Health IT systems. The users allows interactions with other resources provided by OCL like concepts, mappings, collections dashboards and indicators. The users can be part of  group especially in the situations when they are collaborating on a terminology project. Organisations through their  user accounts can subscribe to receive updates from a concept dictionary eg several implementers that use the CIEL dictionary and await updates from the common dropbox account can subscribe for notifications when the CIEL dictionary is updated. 

To track their preferences, users can star and add their comments to concepts and terminologies. OCL is primarily responsible for tracking the user metadata and actions. Regarding roles, there are few use cases <br>
1. For collections owned by users , then they can allow others to modify these collections or allow viewing only of a collection (Edit priviledge)
Roles - owner, subscriber, Anonymous (eg for a quick search)

**URI :** `/rest/v1/user `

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

username
firstName
lastName
organization
location
email

roles
  +uuid
  +display
  +name
  +description
  +privileges
starCount
collections
sources
```

### Representations
GET ref | GET Default | GET full | POST create | POST update
--- | --- | --- | --- | --- |
uuid  <br> url <br> display  | uuid <br> url <br> display <br> username <br> person  <br> roles <br> retired <br> starCount <br> comments <br> collections <br> sources <br> properties <br> links <br> resourceVersion | uuid <br> url <br> display <br> username <br> person  <br> roles <br> retired <br> starCount <br> comments <br> collections <br> sources <br> properties <br> links <br> auditInfo <br> resourceVersion | username  <br> password <br> person <br> roles | username  <br> password <br> person  <br> roles 

### URIs
URL | Description | Response Code
--- | --- | ---
`GET /rest/v1/user` | Get/search active users | OK / Success <br> Not Found
`GET /rest/v1/user/{username}` | Fetch the specified user | OK / Success <br> Not Found
`POST /rest/v1/user/` | Creates a new user | OK / Success <br> Not Found <br> Duplicate
`PUT rest/v1/user/{username}` | Updates an existing user | OK / Success <br> Not Found
`DELETE /rest/v1/user/{username}?!purge`  | Retire/Void the specified user | OK / Success <br> Not Found
`DELETE /rest/v1/user/{username}?purge`  | Delete the specified user | OK / Success <br> Not Found

### Output Samples
```
{ 
    "__type__": "OclUser",

    "uuid" : "8d94f280-c2cc-11de-8d13-0010c6dffd0f",
    "url" : "http://www.openconceptlab.org/api/rest/user/8d94f280-c2cc-11de-8d13-0010c6dffd0f",
    "display" : "jgichoya",
    "dipslayLocale": "en",
    "retired" : false,
    "properties": [],
    "auditInfo": {
        "creator": "admin",
        "dateCreated": "2005-02-17T00:00:00.000+0300",
        "changedBy": null,
        "dateChanged": null
    },
    "resourceVersion": "0.9",

    "username": "jgichoya",
    "firstName": "Judy",
    "lastName": "Wawira",
    "organization": "AMPATH",
    "location": "Kenya",
    "email": "me@me.com",

    "roles": [
        {
            "uuid": "8d94f280-c2cc-11de-8d13-0010c6dffd0f",
            "display": "Owner",
            "name": "Owner",
            "description": "All users with the 'Owner' role will appear in collection userIds ",
            "retired": false,
            "privileges": []
        }
    ],
    "starCount" : {
        "collections" : "23",
        "concepts" : "3" ,
        "sources" : "5"
    },
    "collections": [],
    "sources": []
}
```

### Questions/ issues

* Is user-generated content accessed through the user resource? Examples include stars, comments, ownership of resources, shared resources, etc.
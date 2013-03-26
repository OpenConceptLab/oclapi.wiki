The API exposes a representation of an OCL user.

**URI :** `/rest/v1/user `

### Core Properties
```
uuid
url
active
dateCreated
lastUpdated
username
password
firstName
lastName
properties        # e.g. organization
```

### Questions

* Is user-generated content accessed through the user resource? Examples include stars, comments, ownership of resources, shared resources, etc.

### URIs
URL | Description | Response Code
--- | --- | ---
`GET /rest/v1/user` | Get/search active users | OK / Success <br> Not Found
`GET /rest/v1/user/{username}` | Fetch the specified user | OK / Success <br> Not Found
`POST /rest/v1/user/` | Creates a new user | OK / Success <br> Not Found <br> Duplicate
`PUT rest/v1/user/{username}` | Updates an existing user | OK / Success <br> Not Found
`DELETE /rest/v1/user/{username}?!purge`  | Retire/Void the specified user | OK / Success <br> Not Found
`DELETE /rest/v1/user/{username}?purge`  | Delete the specified user | OK / Success <br> Not Found

### Representations
GET ref | GET Default | GET full | POST create | POST update
--- | --- | --- | --- | --- |
uuid  <br> display <br> links | uuid <br> display <br> username <br> systemId <br> UserProperties <br> person<br> roles <br> retired <br> links<br> resourceVersion | uuid <br> display <br> username <br> systemId <br> UserProperties <br> person<br> roles <br> retired <br> links<br> resourceVersion <br>  auditInfo <br> allRoles <br> proficientLocales  <br> secretQuestion | username  <br> password <br> person <br> systemId <br>userProperties <br> roles <br>proficientLocales <br>secretQuestion | username  <br> password <br> person <br> systemId <br>userProperties <br> roles <br>proficientLocales <br>secretQuestion

### Output Samples
```
{
  "user": [
    { "id" : "jgichoya",
      "uuid" : "99j398736mdu4V2AEB3GfB98a",
      "url" : "http://api.openconceptlab.org/rest/user/99j398736mdu4V2AEB3GfB98a"
      "fullName" : "Judy Gichoya",
      "organization" : "AMPATH",
      "retired" : "FALSE",
      "dateCreated" : "2012-11-15 15:03:01",
      "lastUpdated" : "2012-11-15 15:03:01",
     }

   ]
}

```
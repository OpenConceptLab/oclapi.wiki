# USERS
This object is a top level resource that represents and OCL user.

**URI :** /rest/v1/user 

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
properties [e.g. organization]
```

### Questions

* Is user-generated content accessed through the user resource? Examples include stars, comments, ownership of resources, shared resources, etc.

### URIs
URL | Description | Error Code
--- | --- | ---
GET rest/v1/user | Shows all active users in the system (Default Pages=100) | OK / Success <br> Not Found
GET rest/v1/user/{uid} | Shows user profile of user identified using the uid | OK / Success <br> Not Found
GET rest/v1/user/{uid/starCount} | Shows total stars of user identified using the uid | OK / Success <br> Not Found
GET rest/v1/user/{uid}/stars?source=ciel | Shows concepts that are starred by the user  | OK / Success <br> Not Found
GET rest/v1/user/{uid}/stars?collection={123} | Shows concepts that are starred by the user  | OK / Success <br> Not Found
PUT rest/v1/user/{uid} | Updates an existing user in the system using given parameters | OK / Success <br> Not Found
DELETE rest/v1/user/{uid}?!purge  | Retire/Void a user specified by the uid | OK / Success <br> Not Found
DELETE rest/v1/user/{uid}?purge  | Delete a user specified by the uid | OK / Success <br> Not Found
POST rest/v1/user/ | Creates a new user in the system | OK / Success <br> Not Found <br> Duplicate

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
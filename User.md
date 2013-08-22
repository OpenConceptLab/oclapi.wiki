#### Overview

The API exposes a representation of OCL `users`. Many of the actions supported by the API, such as modifying a collection, require an authenticated user and the authentication information must be passed with the request.



#### Endpoint
* `api.openconceptlab.org/v1/users`



.#### Get a single user
* Get the public version of a user
```
GET /users/:user
```
**Response**
```JSON
{
    "type": "User",

    "uuid": "8d94f280-c2cc-11de-8d13-0010c6dffd0f",
    "username": "johndoe",
    "name": "John Doe",
    "company": "My Company",
    "location": "Kenya",
    "email": "johndoe@me.com",
    "preferredLocale": "en",

    "url": "https://api.openconceptlab.org/v1/users/johndoe",
    "collections_url": "https://api.openconceptlab.org/v1/users/johndoe/collections",
    "sources_url": "https://api.openconceptlab.org/v1/users/johndoe/sources",
    "orgs_url": "https://api.openconceptlab.org/v1/users/johndoe/orgs",

    "orgs": 3,
    "publicCollections": 3,
    "publicSources": 1,
    "starredCollections": 14,
    "starredConcepts": 9,
    "starredSources": 2,

    "createdOn": "2008-01-14T04:33:35Z",
    "updatedOn": "2008-02-18T09:10:16Z"
}
```



#### Get the authenticated user
* Get the non-public version of the authenticated user
* Note that authentication information must be passed with the request. E.g. `curl -u "username" "https://api.openconceptlab.org/v1/user"`
```
GET /user
```
**Response**
* Status Code: 200 OK
* Currently this returns the same JSON response as `GET /users/:user`, but this will change as non-public functionality is added



#### Partial update of the authenticated user
```
POST /user
```
* For the partial update, pass only the fields that will be updated
* Note that authentication information for the user to be updated must be passed with the request. E.g. `curl -u "username" "https://api.openconceptlab.org/v1/user"`
* Input
    * **name** (optional) string - public name
    * **email** (optional) string - public email address
    * **company** (optional) string - public company name
    * **location** (optional) string - public location (e.g. Boston, MA, USA)
    * **preferredLocale** (optional) string - ordered, comma-separated list of preferred locales (e.g. "en", "es", "en,es")
```
{
    "name": "Johnny Doe",
    "email": "jdoe@me.com",
    "company": "My New Company",
    "location": "Eldoret, Kenya",
    "preferredLocale": "en,sw"
}
```
**Response**
* Status Code: 200 OK
* Returns the full, non-public JSON representation of the updated user object, same as `GET /user`.



#### Get all users
* List all users 
* Returns the reference JSON representation only
* Default sort is createdOn ascending - meaning the order in which users were created (???)
```
GET /users
```
**Parameters**
* "q" (optional) - search criteria to filter users
**Response**
```JSON
[
    {
        "username": "johndoe",
        "url": "https://api.openconceptlab.org/v1/users/johndoe"
    }
]
```



#### Administrative editing of users
* Create new user - this must be done through the web application and will use the web app's user account
```
POST /users
```
* Update user
```
POST /users/:user
```
* Deactivates a user account - this must be done through the web application and will use the web app's user account
```
DELETE /users/:user
```



#### Versioning of users
* OCL does not store version history for `users` - edits are in-place and only "createdOn" and "updatedOn" are maintained



#### Considerations
* Include OCL's internal UUID in the GET responses? If this isn't used anywhere, let's remove
* Include "name" in the response from `GET /users`?
* Should all returned resources have the standard `display`, `displayLocale`, `properties`, and `auditInfo` fields like I was originally planning?
* Also support `GET /user` to get the currently authenticated user? (this is similar to GitHub) - note that this would return additional non-public metadata
* Sharing of collections and sources is not here yet - previously these were modeled using `"roles": { "uuid","display","name","description","privileges"}`
* How to retire and/or delete users?
* Possible future functionality:
    * Optional gravatar image for the user


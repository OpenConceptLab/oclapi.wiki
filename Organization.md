#### Overview
The API exposes a representation of OCL `orgs`. `users` are members of `orgs`. `orgs` may "own" `collections` and `sources` in the same way that `users` may. However, `orgs` do not actually perform any edits since they cannot authenticate; instead, `users` which are members of an organization may create new `sources` and `collections` on behalf of an organization.



#### Get a single organization
* Get a single organization - private organizations can only be retrieved with appropriate privileges
```
GET /orgs/:org
```

##### Response
**Response**
* Status code: 200 OK
```JSON
{
	"type": "Organization",

    "uuid": "8d94f280-c2cc-11de-8d13-0010c6dffd0f",
    "id": "My-Organization",
	"name": "My Organization",
	"company": "Company Name",
	"website": "http://myorganization.com/",

	"url": "https://api.openconceptlab.org/v1/orgs/My-Organization",
    "members_url": "https://api.openconceptlab.org/v1/orgs/My-Organization/members",
    "sources_url": "https://api.openconceptlab.org/v1/orgs/My-Organization/sources",
    "collections_url": "https://api.openconceptlab.org/v1/orgs/My-Organization/collections",

	"members": 2,
	"publicCollections": 1,
	"publicSources": 1,

    "createdOn": "2008-01-14T04:33:35Z",
    "updatedOn": "2008-02-18T09:10:16Z"
}
```



#### List organizations
* List all public organizations
```
GET /orgs
```
* List all public organiztions for a user
```
GET /users/:user/orgs
```
* List all public and private organizations for the authenticated user
```
GET /user/orgs
```
** Parameters **
* "q" (optional) - search criteria
** Response **
* Status code: 200 OK
```JSON
[
	{
		"id": "My-Organization",
		"name": "My Organization",
		"url": "https://api.openconceptlab.org/v1/orgs/My-Organization"
	}
]
```



#### Create new organization
* Creates a new organization with the currently authenticated user as a member
* "id" is automatically set based on the submitted "name" field
```
POST /orgs
```
* Input
	* "name" (required) string
	* "company" (optional) string
	* "website" (optional) string
```JSON
{
	"name": "My New Org",
	"company": "My Company Name",
	"website": "http://mycompany.com/"
}
```
**Response**
* Status Code: 200 OK
* Returns the full, non-public JSON representation of the new organization object



#### Update organization
* Update metadata for an organization. Authenticated user must be a member of the organization.
* Note that modifying "name" does not change the value of "id"
```
POST /orgs/:org
```
* Input
	* "name" (optional) string
	* "company" (optional) string
	* "website" (optional) string
```JSON
{
	"name": "My New Organization Name",
	"company": "My Company Name",
	"website": "http://mycompany.com/"
}
```



#### Add new member to organization



#### Remove member from organization



#### Delete an organization



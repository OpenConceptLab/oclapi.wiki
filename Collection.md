The API exposes a representation of a collection of concepts. A collection is a set of one or more concepts from any source, optionally including sort order, annotation, and other metadata.

Base URI : `/rest/v1/collection`

### Core Properties

```
uuid
url
display         # Preferred display name based on current locale
names           # All names for different locales
descriptions    # All descriptions for different locales
owner           # Username of the collection owner
publicAccess    # "Edit", "View", "None"
sharedUsers     # List of usernames and access types - e.g. { [uid]:[accessType={"view"/"edit"}], ... } 
concepts        # List of concept references within this Collection
retired
isEditable      # if other users can change the collection
starCount
dateCreated     # ISO 8601 format e.g. 2011-11-16T14:26:15Z
lastUpdated     # ISO 8601 format e.g. 2011-11-16T14:26:15Z
properties      # Additional custom properties
comments
resources

```

### Representations
The following table summarizes the collection representations returned as default and full REST calls. Annotations and comments are returned on full representations

GET Ref | GET Default | GET Full | POST Create | PUT Update
--- | --- | --- | --- | ---
uuid <br> url <br> display | uuid <br> url <br> display <br> names <br> descriptions <br> owner <br> publicAccess <br> sharedUsers <br> concepts <br> retired <br> dateCreated <br> lastUpdated  <br> isEditable <br> starCount | uuid <br> url <br> display <br> names <br> descriptions <br> owner <br> publicAccess <br> sharedUsers <br> concepts <br> retired <br> dateCreated <br> lastUpdated <br> resourceVersion <br> auditInfo <br> isEditable <br> starCount| names <br> descriptions <br> owner <br> publicAccess <br> sharedUsers <br> concepts <br> retired | names <br> descriptions <br> owner <br> publicAccess <br> sharedUsers <br> concepts <br> retired

### URIs

URL | Description | Response Code
--- | --- | ---
`GET /rest/v1/collection` | Get/search collections | OK / Success <br> Not Found
`GET /rest/v1/collection/{uuid}` | Fetch the specified collection | OK / Success <br> Not Found
`POST /rest/v1/collection` | Creates a new collection | OK / Success <br> Not Found <br> Duplicate
`PUT /rest/v1/collection/{uuid}` | Updates the collection specified by the uuid | OK / Success <br> Not Found
`DELETE /rest/v1/collection/{uuid}`  | Deletes the collection specified by the uuid | OK / Success <br> Not Found


### Output Samples

Please review the [Source Sample](https://github.com/OpenConceptLab/oclapi/blob/master/samples/collection.json) page  for an updated JSON sample of the GET COLLECTIONS request

```
{
	"collection": {
		"uuid": "99j398736mdu4V2AEB3GfB98a",
		"url": "http://api.openconceptlab.org/rest/v1/collection/99j398736mdu4V2AEB3GfB98a",
		"display": "Community Antenatal Care Rwanda",
		"names": [
			{ "name": "Community Antenatal Care Rwanda",
			  "locale": "en",
			  "preferred": "True"
			}
		],
		"descriptions": [
			{ "description"; "Based on the Rwanda RapidSMS program",
			  "locale": "en",
			  "preferred": "True"
			}
		],
		"owner": "jdoe",
		"publicAccess": "View",
		"sharedUsers": [
			{
				"userId": "paynejd",
                                "url" : "/rest/v1/user/8d94f280-c2cc-11de-8d13-0010c6dffd0f",
				"access": "View",
			},
			{
				"userId": "jwawira",
                                "url" : "/rest/v1/user/8d94f280-c2cc-11de-8d13-0010c6dffd0f",
				"access": "Edit",
			}
		],
                "isEditable" : "True" ,
                "starCount " : "4" ,
		"concepts": [  
                       {
				"uuid": "0010c6dffd0f-c2cc-11de-8d13-0010c6dffd0f",
                                "url" : "/rest/v1/concept?source={uid}/0010c6dffd0f-c2cc-11de-8d13-0010c6dffd0f",
			},
			{
				"uuid": "0010c6dffd0f-c2cc-11de-8d13-0010c6dffd0f",
                                "url" : "/rest/v1/concept?source={uid}/0010c6dffd0f-c2cc-11de-8d13-0010c6dffd0f",
			}
		],
		"retired": "False",
		"createdOn": "2012-11-15 15:03:01",
		"lastUpdated": "2013-01-01 09:45:22",
		"properties": {
			"externalResources": [
				{
					"type": "report",
                                        "uuid" : "ResourceUUID",
					"url": "/rest/v1/resource/{ResourceUUID}"
				}
			]
		}
	}
}

```
 
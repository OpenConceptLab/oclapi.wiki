### Overview

The API exposes a representation of a `collection` which is essentially a grouping of concepts for a common purpose eg MCH concepts, Mobile implementers concepts etc. A collection is a set of one or more concepts from any source, optionally including sort order, annotation, and other metadata.

URI : `/rest/v1/collection`

### Core Properties

```
uuid
url
display         # Preferred display name based on current locale
displayLocale   # Locale of the display name
names           # All names for different locales
descriptions    # All descriptions for different locales
owner           # Username of the collection owner
publicAccess    # "Edit", "View", "None"
sharedUsers     # List of usernames and access types - e.g. { [uid]:[accessType={"view"/"edit"}], ... } 
concepts        # List of concept references within this Collection
retired
isEditable      # if other users can change the collection
star
   starCount
   user         #username
comments
resources
properties      # Additional custom properties
links
auditInfo
   creator      #username
   dateCreated  #datetime e.g. 2011-11-16T14:26:15Z
   changedBy    #username
   dateChanged  #datetime e.g. 2011-11-16T14:26:15Z
resourceVersion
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
	"collection": {
		"uuid": "8d492ee0-c2cc-11de-8d13-0010c6dffd0f",
		"url": "http://www.openconceptlab.org/api/rest/v1/collection/8d492ee0-c2cc-11de-8d13-0010c6dffd0f",
		"display": "Community Antenatal Care Rwanda",
                "displayLocale" : "en",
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
				"username": "paynejd",
				"access": "View",
			},
			{
				"username": "jwawira",
				"access": "Edit",
			}
		],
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
                "isEditable" : "True" ,
                "star" : [
			{
				"starCount": "4",
				"username": "judy1",
				"username": "judy2",
				"username": "judy3",
				"username": "judy4",
			}
		],
                "comments" : [
                        { 
                                "username" : "john",
                                "comment" : "this is the best collection i have ever seen"
                        }
                ],
                "resources" : [
                        { 
                                "uuid" : "0010c6dffd0f-c2cc-11de-8d13-0010c6dffd0f",
                                "name" : "forms for MCH initial encounter",
                                "externalLink" : "http://formhub.com/judy/form/123"
                        }
                ],
                "properties":  [
                               "hl7Code": "9393",
                               "openmrsResourceVersion": "1.8"
                ],
                "links": [
                     {
                               "uri": "/rest/v1/collection/8d492ee0-c2cc-11de-8d13-0010c6dffd0f",
                               "rel": "self"
                     }
                 ],                
                "auditInfo": {
                               "creator": "admin",
                               "dateCreated": "2005-02-17T00:00:00.000+0300",
                               "changedBy": null,
                               "dateChanged": null
                 },
                "resourceVersion": "0.9"
	}
}

```

### Normalization across Sources

N/A
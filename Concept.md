The API exposes a representation of a concept. Each concept belongs to exactly one source. Properties that are common across all source types are considered core.

**URI:** `/rest/v1/concept` 

Example uses:
* `GET /rest/v1/concept?q=malaria` - search concepts for malaria
* `GET /rest/v1/concept/{conceptid}` - access a specific concept
* `GET /rest/v1/concept/?source={sourceid}` - get concepts that are part of the specified source
* `GET /rest/v1/concept/?collection={collectionid}` - get concepts that are part of the specified collection

## Resource Properties
```
id
uuid
display      # preferred name of current locale
datatype
class
retired
version
source       # e.g. "ciel", "loinc", etc.
starCount    # possibly remove this??

names { uuid, locale, name, url }
descriptions { uuid, locale, description, url }
mappings { source, mapType, mapCode, url }         # include inverse mappings (??)
collections { uuid, name }

properties {
  isSet
  setMembers
  setSiblings
  questions
  answers
  numeric_hi_absolute
  numeric_hi_critical
  numeric_hi_normal
  numeric_low_absolute
  numeric_low_critical
  numeric_low_normal
  units
}
```

## URLs
URL | Description | Response Code
--- | --- | ---
`GET rest/v1/concept` | Get/search all non-retired concepts | OK / Success <br> Not Found
`GET rest/v1/concept/{uuid}` | Get concept with the specified uuid | OK / Success <br> Not Found
`POST rest/v1/concept` | Creates a new concept <br> The message must have a concept name, source, class and datatype at minimum | OK / Success <br> Not Found <br> Duplicate
`PUT rest/v1/concept/{uuid}` | Updates the existing concept with the specified uuid | OK / Success <br> Not Found
`DELETE rest/v1/concept/{uuid}` | Deletes the concept with the specified uuid | OK / Success <br> Not Found



## Concept Subresources

Mappings, stars, and comments for a concept may be accessed as a child resource of the concept.

### Mapping

**URI:** `/rest/v1/concept/{conceptid}/mapping`

#### Mapping Core Properties
```
source
mapType
mapCode
```

#### Mapping URIs

URL | Description | Response Code
--- | --- | ---
`GET rest/v1/concept/{conceptid}/mapping` | Get all mappings for the specified concept | OK / Success <br> Not Found
`GET /rest/v1/concept/{conceptid}/mapping?source=loinc` | Get all Loinc mappings for the concept | OK / Success <br> Not Found
`GET /rest/v1/concept/{conceptid}/mapping?maptype={mapType}` | Get all mappings of specified map type | OK / Success <br> Not Found
`POST rest/v1/concept/{conceptid}/mapping` | Creates new mapping for the specified concept; Message body must contain the source, map type, and map code | OK / Success <br> Not Found <br> Duplicate
`DELETE rest/v1/concept/{conceptid}/mapping` | Deletes mapping identified by the source and mapCode in the message body | OK / Success <br> Not Found

The above modeling assumes that a mapping does not have a `uuid` and does not support `PUT`.



### Star

**URI:** `/rest/v1/concept/{conceptid}/star`

Users may "star" or "unstar" concepts, similar to stars in Gmail. The status of a star is queried or set for a user through `GET`, `POST` or `DELETE` with the username as the part of the url: `GET /rest/v1/concept/{conceptid}/star/{username}`. Note that `starCount` is a field of the `concept` resource. For example, set the status of a star to "on" for a particular user:

```
POST /rest/v1/concept/1234567890/star/jdoe
```

To remove a star for a user:

```
DELETE /rest/v1/concept/1234567890/star/jdoe
```

#### Core properties

```
username
dateStarred
state {true/false}
```

#### Star URIs

URL | Description | Response Code
--- | --- | ---
`GET /rest/v1/concept/{conceptid}/star` | Returns the star count of the concept | OK / Success <br> Not Found
`GET /rest/v1/concept/{conceptid}/star?allProperties=true` | Returns a list of users who starred the concept and the date when it was starred (Full representation) | OK / Success <br> Not Found
`POST /rest/v1/concept/{conceptid}/star/{username}` | Sets the star state to "on" for the concept/user. Message body is ignored. | OK / Success <br> Not Found <br> Duplicate/No change(??)
`DELETE /rest/v1/concept/{conceptid}/star/{username}` | Sets the star state to "off" for the concept/user. | OK / Success <br> Not Found


??? How do we request all the stars for a specific user with the above modeling? Possibly better to treat stars as a top-level concept? 

```
GET /rest/v1/star?username={username}         # get all concepts & collections that the user has starred
GET /rest/v1/star?type={concept/collection}   # filter by the type of starred object
GET /rest/v1/star?conceptid={conceptid}       # filter by conceptid
GET /rest/v1/star?source={source}             # filter by source

POST /rest/v1/star
{
  "conceptid": {conceptid},
  "username": {username}
}

DELETE /rest/v1/star
{
  "conceptid": {conceptid}
  "username": {username}
}
```

#### Star Parameters

_**FILTER**_
One can filter the results returned by passing in the following parameters
* Name of user e.g. <br>
`GET rest/v1/concept/{conceptid}/star?username=jgichoya` <br>
This will return a list of all concepts that are starred by the user jgichoya




### Comment

**URI:** `/rest/v1/concept/{conceptid}/comment`

Users may add comments or annotation to a concept (or collection) similar to a discussion board. Example:

```
POST /rest/v1/concept/{conceptid}/comment
Body content:
{
  "username": "jdoe",
  "comment": "body of the comment goes here..."
}
```

??? Like stars, it may be better for comments to be a top-level resource?

```
GET /rest/v1/comment?username={username}         # get all comments that the user created
GET /rest/v1/comment?type={concept/collection}   # filter comments by the type of object
GET /rest/v1/comment?conceptid={conceptid}       # filter comments by conceptid
GET /rest/v1/comment?source={source}             # filter comments by source

POST /rest/v1/comment
{
  "conceptid": {conceptid},
  "username": {username},
  "comment": "...comment body..."
}

DELETE /rest/v1/comment/uuid
```


#### Core properties
```
uuid
username
comment
dateCreated
```

#### Comment URIs

URL | Description | Response Code
--- | --- | ---
`GET rest/v1/concept/{conceptid}/comment` | Get/search all comments for the concept | OK / Success <br> Not Found
`POST /rest/v1/concept/{conceptid}/comment` | Creates a new comment for the concept <br> <br> Message format <br> <br> { "updateType": "comment", <br>  "update": { <br> "username": "paynejd" <br> } <br> } <br>  | OK / Success <br> Not Found <br> Duplicate
`PUT /rest/v1/concept/{conceptid}/comment/{uuid}` | Updates a comment of the specified active concept specified by the uid <br> <br> Message format <br> <br> ` {"testing this comment " :”jgichoya”} ` | OK / Success <br> Not Found
`DELETE /rest/v1/concept/{conceptid}/comment/{uuid}` | Deletes a concept comment  specified by the uid | OK / Success <br> Not Found


#### Comment Parameters

_**FILTER**_

One can filter the results returned by passing in the following parameters
* Name of user e.g. <br>
` GET rest/v1/concept/{uid}/comment?user=’jgichoya’ `



## Output Sample

Please review the [Source Sample](https://github.com/OpenConceptLab/oclapi/blob/master/samples/source.ciel.concept.1894.json) page for a comprehensive JSON sample of the GET COLLECTIONS request

```
{
	"concept": {
		"id": "ciel_1894",
		"concept_id": "1894",
		"uuid": "ciel_1894AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA",
		"url": "http://api.openconceptlab.org/rest/v1/concept/ciel_1894AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA",
		"ciel":"1894",
		"dict":"ciel",
		"retired": "false",
		"last_updated": "2010-02-18T05:00:00Z",
		"created": "2010-02-18T05:00:00Z",
		"is_set": "false",
		"class": "Question",
		"datatype": "Coded",
		"names": [
			{
				"locale": "en",
				"name": "Newborn cried after birth",
				"preferred": "true"
			}
		],
		"descriptions": [
			{
				"locale": "en",
				"description": "Did the newborn baby cry after birth (even a little)"
			}
		],
		"answers": [
			{
				"id": "ciel_1065",
				"name": "YES"
			},
			{
				"id": "ciel_1066",
				"name": "NO"
			},
			{
				"id": "ciel_1067",
				"name": "UNKNOWN"
			}
		],
		"mappings": [
			{
				"mapSource": "snomed",
				"mapCode": "364737004",
				"mapType": "same as"
			},
			{
				"mapSource": "snomed-mvp",
				"mapCode": "18941000105009",
				"mapType": "same as"
			}
		]
	}
}

```



## ~~Removed~~
URI : Concepts can be viewed in 2 ways (1) as a **sub resource** for collections and sources OR (2) as a **top level resource** <br>
* To access concept as a subresource, one must pass in the name of the source or the id of the collection e.g <br>
` rest/v1/source/ciel/concept ` <br> or <br>
` rest/v1/collection/{1234}/concept `
* As a top level resource <br>
` /rest/v1/concept?source=ciel ` to get concepts in the ciel dictionary <br>
or <br> ` /rest/v1/concept?collection=1234 `  to get concepts in the collections with id 1234
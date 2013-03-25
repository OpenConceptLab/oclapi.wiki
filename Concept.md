**URI:** `/rest/v1/concept` 

Uses:
* `/rest/v1/concept/[uuid]`
* `/rest/v1/concept/?source=ciel`
* `/rest/v1/concept?collection=1234`

## Core Properties
```
id
uuid
display      # preferred name of current locale
datatype
class
retired
version
starCount

names { uuid, locale, name }
descriptions { uuid, locale, description }
mappings { mapType, mapSource, mapCode }
inverseMappings { mapType, mapSource, mapCode }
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

## URIs
URL | Description | Response Code
--- | --- | ---
GET rest/v1/concept | Get/search all active concepts in the system (Default Pages=100) | OK / Success <br> Not Found
GET rest/v1/concept/{uuid} | Returns concept with unique id eg 123 from the ciel dictionary | OK / Success <br> Not Found
POST rest/v1/concept | Creates a new concept <br> The message must have a concept name, source, class and datatype at minimum | OK / Success <br> Not Found <br> Duplicate
PUT rest/v1/concept/{uuid} | Updates a component of an active concept specified by the uid | OK / Success <br> Not Found
DELETE rest/v1/concept/{uuid} | Deletes a concept specified by the uuid | OK / Success <br> Not Found


## Concept Subresources

Mappings, stars, and comments for a concept may be accessed as a child resource of the concept.

### Mapping

**URI:** `/rest/v1/concept/[conceptid]/mapping`

#### Mapping Core Properties
```
id
uuid
referenceTerm
mapType
source
```

#### Mapping URIs

URL | Description | Response Code
--- | --- | ---
GET rest/v1/concept/{uid}/map | Shows all active concepts mappings from the specified source in the system(Default Pages=100) | OK / Success <br> Not Found
GET /rest/v1/concept/{uid}/map/loinc | Get all Loinc mappings for the concept| OK / Success <br> Not Found
GET /rest/v1/concept/{uid}/map/loinc?maptype=[type] | Get all Loinc mappings of specified type | OK / Success <br> Not Found
GET /rest/v1/concept/12345-6/mapping  | Get/search all inverse Loinc mappings | OK / Success <br> Not Found
GET /rest/v1/concept/12345-6/mapping/ciel | Get all inverse Loinc mappings for ciel | OK / Success <br> Not Found
GET /rest/v1/concept/12345-6/mapping/ciel?maptype=[type] | Get all inverse Loinc mappings for ciel of a  specified type | OK / Success <br> Not Found
PUT /rest/v1/concept/{uid}/map | Updates a mapping of the specified concept specified by the uid <br> Message should have the mapping source and the corresponding concept code <br> ` {"SNOMED_CT": "12345"} ` | OK / Success <br> Not Found
DELETE rest/v1/concept/{uid}/map | Deletes all mappings of a concept specified by the uid | OK / Success <br> Not Found
DELETE rest/v1/concept/{uid}/map/?mapid | Deletes a single mapping of a concept specified by the uid | OK / Success <br> Not Found
POST rest/v1/concept/{uid}/map | Creates a new mapping for a concept specified by the unique id | OK / Success <br> Not Found <br> Duplicate



### Star

**URI:** `/rest/v1/concept/[conceptid]/star`

Users may "star" or "unstar" concepts, similar to stars in Gmail. The state of a star is queried or set for a particular user through `GET`, `POST` or `DELETE` with the username as the message body. Note that `starCount` is a field of the concept resource. Example:

```
POST /rest/v1/concept/[conceptid]/star
Body content:
{"username": "jdoe"}
```

#### Core properties

```
uid
user
dateStarred
starState {TRUE} if checked
```

#### STAR URIs

URL | Description | Response Code
--- | --- | ---
GET /rest/v1/concept/{uid}/starCount | Returns a star count of the specified concept (default) | OK / Success <br> Not Found
GET /rest/v1/concept/{uid}/starCount?allProperties=TRUE | Returns a list of users who starred the concept and the date when it was starred (Full representation) | OK / Success <br> Not Found
PUT /rest/v1/concept/{uid}/star/?staruid={uid} | Updates a star state (boolean) of the specified active concept specified by the uid <br> <br> Message format <br> <br>  ` {"TRUE" :”jgichoya”} ` | OK / Success <br> Not Found
DELETE /rest/v1/concept/{uid}/star/?staruid=1234 | Deletes a concept star by the uid | OK / Success <br> Not Found
POST /rest/v1/concept/{uid}/star | Creates a new star for a concept in the specified dictionary in this case CIEL <br> <br> Message format <br> <br> { "updateType": "star", <br>  "update": { <br> "uid": "paynejd" <br> "star" : "TRUE" } <br> } <br> | OK / Success <br> Not Found <br> Duplicate

**NOTE:** All concepts by default have no stars so when a star is added the star value becomes TRUE

#### Star Parameters

_**FILTER**_
One can filter the results returned by passing in the following parameters
* Name of user e.g. <br>
` GET rest/v1/concept/{conceptid}/star?user=’jgichoya’ ` <br>
This will return a list of all concepts that are starred by the user jgichoya




### Comment

**URI:** `/rest/v1/concept/{conceptid}/comment`

Users may add comments or annotation onto a concept similar to a discussion board. Example:

```
POST /rest/v1/concept/[conceptid]/comment
Body content:
{
  "username": "jdoe",
  "comment": "body of the comment goes here..."
}
```

#### Core properties
```
uid
user
description
dateCreated
```

#### COMMENT URIs

URL | Description | Response Code
--- | --- | ---
GET rest/v1/concept/{uid}/comment | Shows all concepts comments in the system(Default Pages=100) from the specified source | OK / Success <br> Not Found
PUT /rest/v1/concept/{uid}/comment/?commentuid={uid} | Updates a comment of the specified active concept specified by the uid <br> <br> Message format <br> <br> ` {"testing this comment " :”jgichoya”} ` | OK / Success <br> Not Found
DELETE /rest/v1/concept/{uid}/comment/?commentuid=1234 | Deletes a concept comment  specified by the uid | OK / Success <br> Not Found
POST /rest/v1/concept/{uid}/comment | Creates a new comment in the specified dictionary in this case CIEL <br> <br> Message format <br> <br> { "updateType": "comment", <br>  "update": { <br> "uid": "paynejd" <br> } <br> } <br>  | OK / Success <br> Not Found <br> Duplicate

#### COMMENT PARAMETERS

_**FILTER**_

One can filter the results returned by passing in the following parameters
* Name of user e.g. <br>
` GET rest/v1/concept/{uid}/comment?user=’jgichoya’ `

_**COUNT**_

Limits the number of results to return <br>
` GET rest/v1/concept/{uid}/comment/?count=20 `



## OUTPUT SAMPLES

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

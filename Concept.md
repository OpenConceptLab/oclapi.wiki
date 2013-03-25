# CONCEPTS
URI : Concepts can be viewed in 2 ways (1) as a **sub resource** for collections and sources OR (2) as a **top level resource** <br>
* To access concept as a subresource, one must pass in the name of the source or the id of the collection e.g <br>
` rest/v1/source/ciel/concept ` <br> or <br>
` rest/v1/collection/{1234}/concept `

* As a top level resource <br>
` /rest/v1/concept?source=ciel ` to get concepts in the ciel dictionary <br>
or <br> ` /rest/v1/concept?collection=1234 `  to get concepts in the collections with id 1234

# CONCEPT AS A SUBRESOURCE OF SOURCE
URI : ` rest/v1/source/ciel/concept `

Core Properties
```
id
uuid
name
retired
short_name
description
datatype
Numeric 
   datatype [hi_absolute,hi_critical,hi_normal,units,low_absolute,low_critical,low_normal]
conceptClass
isSet
setMembers
version
Questions
answers
locale
```

**Subresources of concept**
```
map [[Maptype,Source,referenceTerm]]
star
comments/annotations
```

### URIs
URL | Description | Error Code
--- | --- | ---
GET rest/v1/source/ciel/concept | Shows all active concepts (not retired) in the system(Default Pages=100) | OK / Success <br> Not Found
GET rest/v1/source/ciel/concept/{uid} | Returns concept with unique id eg 123 from the ciel dictionary | OK / Success <br> Not Found
PUT rest/v1/source/ciel/concept/{uid} | Updates a component of an active concept specified by the uid | OK / Success <br> Not Found
DELETE rest/v1/source/ciel/concept/{uid} | Deletes a concept specified by the uid | OK / Success <br> Not Found
POST rest/v1/source/ciel/concept/ | Creates a new concept in the specified dictionary in this case CIEL <br> The message must have a concept name, class and datatype as a minimum | OK / Success <br> Not Found <br> Duplicate

### Subresources for Concepts

### **MAP**

**URI** : /rest/v1/source/ciel/concept/{uid}/map

**MAP Core Properties**
```
id
uuid
referenceTerm
mapType
source
```

**MAP URIs**

URL | Description | Error Code
--- | --- | ---
GET rest/v1/source/ciel/concept/{uid}/map | Shows all active concepts mappings from the specified source in the system(Default Pages=100) | OK / Success <br> Not Found
GET /rest/v1/source/ciel/concept/{uid}/map/loinc | Get all Loinc mappings for the concept| OK / Success <br> Not Found
GET /rest/v1/source/ciel/concept/{uid}/map/loinc?maptype=[type] | Get all Loinc mappings of specified type | OK / Success <br> Not Found
GET /rest/source/loinc/concept/12345-6/mapping  | Get/search all inverse Loinc mappings | OK / Success <br> Not Found
GET /rest/source/loinc/concept/12345-6/mapping/ciel | Get all inverse Loinc mappings for ciel | OK / Success <br> Not Found
GET /rest/source/loinc/concept/12345-6/mapping/ciel?maptype=[type] | Get all inverse Loinc mappings for ciel of a  specified type | OK / Success <br> Not Found
PUT /rest/v1/source/ciel/concept/{uid}/map | Updates a mapping of the specified concept specified by the uid <br> Message should have the mapping source and the corresponding concept code <br> ` {"SNOMED_CT": "12345"} ` | OK / Success <br> Not Found
DELETE rest/v1/source/ciel/concept/{uid}/map | Deletes all mappings of a concept specified by the uid | OK / Success <br> Not Found
DELETE rest/v1/source/ciel/concept/{uid}/map/?mapid | Deletes a single mapping of a concept specified by the uid | OK / Success <br> Not Found
POST rest/v1/source/ciel/concept/{uid}/map | Creates a new mapping for a concept specified by the unique id | OK / Success <br> Not Found <br> Duplicate

### **COMMENTS/ANNOTATIONS**

Are subresources of concepts and collections

**URI:** /rest/v1/source/ciel/concept/{uid}/comment

**Core properties**

```
uid
user
description
dateCreated
```

**COMMENT URIs**

URL | Description | Error Code
--- | --- | ---
GET rest/v1/source/ciel/concept/{uid}/comment | Shows all concepts comments in the system(Default Pages=100) from the specified source | OK / Success <br> Not Found
PUT /rest/v1/source/ciel/concept/{uid}/comment/?commentuid={uid} | Updates a comment of the specified active concept specified by the uid <br> <br> Message format <br> <br> ` {"testing this comment " :”jgichoya”} ` | OK / Success <br> Not Found
DELETE /rest/v1/source/ciel/concept/{uid}/comment/?commentuid=1234 | Deletes a concept comment  specified by the uid | OK / Success <br> Not Found
POST /rest/v1/source/ciel/concept/{uid}/comment | Creates a new comment in the specified dictionary in this case CIEL <br> <br> Message format <br> <br> { "updateType": "comment", <br>  "update": { <br> "uid": "paynejd" <br> } <br> } <br>  | OK / Success <br> Not Found <br> Duplicate

**COMMENT PARAMETERS**

_**FILTER**_

One can filter the results returned by passing in the following parameters
* Name of user e.g. <br>
` GET rest/v1/source/ciel/concept/{uid}/comment?user=’jgichoya’ `

_**COUNT**_

Limits the number of results to return <br>
` GET rest/v1/source/ciel/concept/{uid}/comment/?count=20 `

### **STARS**

Are subresources of concepts and collections

**URI :** /rest/v1/source/ciel/concept/{uid}/starCount

**Core properties**

```
uid
user
dateStarred
StarState {TRUE} if checked
```

**STAR URIs**

URL | Description | Error Code
--- | --- | ---
GET /rest/v1/source/ciel/concept/{uid}/starCount | Returns a star count of the specified concept (default) | OK / Success <br> Not Found
GET /rest/v1/source/ciel/concept/{uid}/starCount?allProperties=TRUE | Returns a list of users who starred the concept and the date when it was starred (Full representation) | OK / Success <br> Not Found
PUT /rest/v1/source/ciel/concept/{uid}/star/?staruid={uid} | Updates a star state (boolean) of the specified active concept specified by the uid <br> <br> Message format <br> <br>  ` {"TRUE" :”jgichoya”} ` | OK / Success <br> Not Found
DELETE /rest/v1/source/ciel/concept/{uid}/star/?staruid=1234 | Deletes a concept star by the uid | OK / Success <br> Not Found
POST /rest/v1/source/ciel/concept/{uid}/star | Creates a new star for a concept in the specified dictionary in this case CIEL <br> <br> Message format <br> <br> { "updateType": "star", <br>  "update": { <br> "uid": "paynejd" <br> "star" : "TRUE" } <br> } <br> | OK / Success <br> Not Found <br> Duplicate

**NOTE:** All concepts by default have no stars so when a star is added the star value becomes TRUE

**COMMENT PARAMETERS**

_**FILTER**_
One can filter the results returned by passing in the following parameters
* Name of user e.g. <br>
` GET rest/v1/source/ciel/concept/star?user=’jgichoya’ ` <br>
This will return a list of all concepts that are starred by the user jgichoya

***

# CONCEPT AS A TOP LEVEL RESOURCE 

Concept as a top level resource can be accessed via source or collection

**URI:** <br>
` /rest/v1/concept?source=ciel ` to get concepts in the ciel dictionary <br> 
or <br> ` /rest/v1/concept?collection=1234 `  to get concepts in the collections with id 1234

Core Properties
```
id
uuid
name
retired
short_name
description
datatype
Numeric 
   datatype [hi_absolute,hi_critical,hi_normal,units,low_absolute,low_critical,low_normal]
conceptClass
isSet
setMembers
version
Questions
answers
locale
```

**Subresources of concept**
```
map [[Maptype,Source,referenceTerm]]
star
comments/annotations
```

### URIs
URL | Description | Error Code
--- | --- | ---
GET /rest/v1/concept?source=ciel | Shows all active concepts (not retired) in the CIEL dictionary(Default Pages=100) | OK / Success <br> Not Found
GET /rest/v1/concept?collection=1234 | Shows all active concepts (not retired) in the collection 1234 (Default Pages=100) | OK / Success <br> Not Found
GET /rest/v1/concept?source=ciel/{uid} | Returns concept with unique id eg 123 from the ciel dictionary | OK / Success <br> Not Found
GET /rest/v1/concept?collection={uid}/{uid} | Returns concept with unique id eg 123 from the specified/identified collection | OK / Success <br> Not Found
PUT /rest/v1/concept?source=ciel/{uid} | Updates a component of an active concept specified by the uid in the ciel dictionary| OK / Success <br> Not Found
PUT /rest/v1/concept?collection={uid}/{uid} | Updates a component of an active concept specified by the uid in the collection (identified bu UID) | OK / Success <br> Not Found
DELETE /rest/v1/concept?source=ciel/{uid} | Deletes a concept specified by the uid in the source (CIEL)| OK / Success <br> Not Found
DELETE /rest/v1/concept?collection={uid}/{uid} | Deletes a concept specified by the uid in the collection (CIEL)| OK / Success <br> Not Found
POST /rest/v1/concept?source=ciel | Creates a new concept in the specified dictionary in this case CIEL <br> The message must have a concept name, class and datatype as a minimum | OK / Success <br> Not Found <br> Duplicate
POST /rest/v1/concept?collection={uid} | Creates a new concept in the specified collection  <br> The message must have a concept name | OK / Success <br> Not Found <br> Duplicate

### Subresources for Concepts

### **MAP**

**URI** : ` /rest/v1/concept?source=ciel/{uid}/map ` or ` /rest/v1/concept?collection={uid}/map `

**MAP Core Properties**
```
id
uuid
referenceTerm
mapType
source
```

**MAP URIs**

URL | Description | Error Code
--- | --- | ---
GET /rest/v1/concept?source=ciel/{uid}/map | Shows all active concepts mappings from the specified source in the system(Default Pages=100) | OK / Success <br> Not Found
GET /rest/v1/concept?collection={uid}/{uid}/map | Shows all active concepts mappings from the specified collection in the system(Default Pages=100) | OK / Success <br> Not Found
GET /rest/v1/concept?source=ciel/{uid}/map/loinc | Get all Loinc mappings for the concept from the specified source (CIEL) | OK / Success <br> Not Found
GET /rest/v1/concept?collection={uid}/{uid}/map/loinc | Get all Loinc mappings for the concept from the specified collection | OK / Success <br> Not Found
GET /rest/v1/concept?source=ciel/{uid}/map/loinc?maptype=[type] | Get all Loinc mappings of specified type from CIEL | OK / Success <br> Not Found
GET /rest/v1/concept?collection={uid}/{uid}/map/loinc?maptype=[type] | Get all Loinc mappings of specified type from a specified concept in a  collection | OK / Success <br> Not Found
GET /rest/v1/concept?source=loinc/12345-6/mapping  | Get/search all inverse Loinc mappings in BOTH sources and collections | OK / Success <br> Not Found
GET /rest/v1/concept?source=loinc/12345-6/mapping/ciel | Get all inverse Loinc mappings for ciel | OK / Success <br> Not Found
GET /rest/v1/concept?source=loinc/12345-6/mapping/?collection={uid} | Get all inverse Loinc mappings for a collection identified by the uid | OK / Success <br> Not Found
GET /rest/v1/concept?source=loinc/12345-6/mapping/ciel?maptype=[type] | Get all inverse Loinc mappings for ciel of a  specified type | OK / Success <br> Not Found
GET /rest/source/loinc/concept/12345-6/mapping/?collection={uid}&maptype=[type] | Get all inverse Loinc mappings for a specific collection of a  specified type | OK / Success <br> Not Found
PUT /rest/v1/concept?source=ciel/{uid}/map | Updates a mapping of the specified concept specified by the uid to a source (CIEL) <br> Message should have the mapping source and the corresponding concept code <br> ` {"SNOMED_CT": "12345"} ` | OK / Success <br> Not Found
PUT /rest/v1/concept?collection={uid}/{uid}/map | Updates a mapping of the specified concept specified by the uid  to a collection <br> Message should have the mapping source and the corresponding concept code <br> ` {"SNOMED_CT": "12345"} ` | OK / Success <br> Not Found
DELETE /rest/v1/concept?source=ciel/{uid}/map | Deletes all mapping of a concept in a source specified by the uid | OK / Success <br> Not Found
DELETE /rest/v1/concept?source=ciel/{uid}/map/mapuid | Deletes a single mapping of a concept in a source specified by the uid | OK / Success <br> Not Found
DELETE /rest/v1/concept?collection={uid}/{uid}/map | Deletes all mapping of a concept in a collection specified by the uid | OK / Success <br> Not Found
DELETE /rest/v1/concept?collection={uid}/{uid}/map/mapuid | Deletes a single mapping of a concept in a collection specified by the uid | OK / Success <br> Not Found
POST /rest/v1/concept?source=ciel/{uid}/map | Creates a new mapping for a concept within a source specified by the unique id | OK / Success <br> Not Found <br> Duplicate
POST /rest/v1/concept?collection={uid}/{uid}/map | Creates a new mapping for a concept within a source specified by the unique id | OK / Success <br> Not Found <br> Duplicate

### **COMMENTS/ANNOTATIONS**

Are subresources of concepts and collections

**URI:** /rest/v1/concept?source=ciel/{uid}/comment OR /rest/v1/concept?collection={uid}/{uid}/comment

**Core properties**

```
uid
user
description
dateCreated
```

**COMMENT URIs**

URL | Description | Error Code
--- | --- | ---
GET /rest/v1/concept?source=ciel/{uid}/comment | Shows all concepts comments in the specified source(Default Pages=100) from the specified source | OK / Success <br> Not Found
GET /rest/v1/concept?collection={uid}/{uid}/comment | Shows all concepts comments in the specified collection (Default Pages=100) from the specified source | OK / Success <br> Not Found
PUT /rest/v1/concept?source=ciel/{uid}/comment/?commentuid={uid} | Updates a comment of the specified active concept specified by the uid within a source<br> <br> Message format <br> <br> ` {"testing this comment " :”jgichoya”} ` | OK / Success <br> Not Found
PUT /rest/v1/concept?collection={uid}/{uid}/comment/?commentuid={uid} | Updates a comment of the specified active concept specified by the uid within a collection<br> <br> Message format <br> <br> ` {"testing this comment " :”jgichoya”} ` | OK / Success <br> Not Found
DELETE /rest/v1/concept?source=ciel/{uid}/comment/?commentuid=1234 | Deletes a concept comment in a source specified by the uid | OK / Success <br> Not Found
DELETE /rest/v1/concept?collection={uid}/{uid}/comment/?commentuid=1234 | Deletes a concept comment in a collection specified by the uid | OK / Success <br> Not Found
POST rest/v1/concept?source=ciel/{uid}/comment | Creates a new comment in the specified dictionary in this case CIEL <br> <br> Message format <br> <br> { "updateType": "comment", <br>  "update": { <br> "uid": "paynejd" <br> } <br> } <br>  | OK / Success <br> Not Found <br> Duplicate
POST rest/v1/concept?collection={uid}/{uid}/comment | Creates a new comment in the specified dictionary in this case CIEL <br> <br> Message format <br> <br> { "updateType": "comment", <br>  "update": { <br> "uid": "paynejd" <br> } <br> } <br>  | OK / Success <br> Not Found <br> Duplicate

**COMMENT PARAMETERS**

_**FILTER**_

One can filter the results returned by passing in the following parameters
* Name of user e.g. <br>
` GET rest/v1/concept?source=ciel/{uid}/comment?user=’jgichoya’ `
` GET rest/v1/concept?collection={uid}/{uid}/comment?user=’jgichoya’ `

_**COUNT**_

Limits the number of results to return <br>
` GET rest/v1/concept?source=ciel/{uid}/comment/?count=20 `
` GET rest/v1/concept?collection={uid}/{uid}/comment/?count=20 `

### **STARS**

Are subresources of concepts and collections

**URI :** rest/v1/concept?source=ciel/{uid}/starCount OR 
rest/v1/concept?collection={uid}/{uid}/starCount

**Core properties**

```
uid
user
dateStarred
StarState {TRUE} if checked
```

**STAR URIs**

URL | Description | Error Code
--- | --- | ---
GET rest/v1/concept?source=ciel/{uid}/starCount | Returns a star count of the specified concept (default) in a source | OK / Success <br> Not Found
GET rest/v1/concept?collection={uid}/{uid}/starCount | Returns a star count of the specified concept (default) in a collection | OK / Success <br> Not Found
GET rest/v1/concept?source=ciel/{uid}/starCount?allProperties=TRUE | Returns a list of users who starred the concept and the date when it was starred (Full representation) from a source | OK / Success <br> Not Found
GET rest/v1/concept?collection={uid}/{uid}/starCount?allProperties=TRUE | Returns a list of users who starred the concept and the date when it was starred (Full representation) from a collection | OK / Success <br> Not Found
PUT /rest/v1/concept?source=ciel/{uid}/star/?staruid={uid} | Updates a star state (boolean) of the specified active concept in a source specified by the uid <br> <br> Message format <br> <br>  ` {"TRUE" :”jgichoya”} ` | OK / Success <br> Not Found
PUT /rest/v1/concept?collection={uid}/{uid}/star/?staruid={uid} | Updates a star state (boolean) of the specified active concept in a source specified by the uid <br> <br> Message format <br> <br>  ` {"TRUE" :”jgichoya”} ` | OK / Success <br> Not Found
DELETE /rest/v1/concept?source=ciel/{uid}/star/?staruid=1234 | Deletes a concept star in a source identified by the uid | OK / Success <br> Not Found
DELETE /rest/v1/concept?collection={uid}/{uid}/star/?staruid=1234 | Deletes a concept star in a collection identified by the uid | OK / Success <br> Not Found
POST /rest/v1/concept?source=ciel/{uid}/star | Creates a new star for a concept in the specified dictionary in this case CIEL <br> <br> Message format <br> <br> { "updateType": "star", <br>  "update": { <br> "uid": "paynejd" <br> "star" : "TRUE" } <br> } <br> | OK / Success <br> Not Found <br> Duplicate
POST /rest/v1/concept?collection={uid}/{uid}/star | Creates a new star for a concept in the specified collection  <br> <br> Message format <br> <br> { "updateType": "star", <br>  "update": { <br> "uid": "paynejd" <br> "star" : "TRUE" } <br> } <br> | OK / Success <br> Not Found <br> Duplicate

**NOTE:** All concepts by default have no stars so when a star is added the star value becomes TRUE

**COMMENT PARAMETERS**

_**FILTER**_
One can filter the results returned by passing in the following parameters
* Name of user e.g. <br>
` GET /rest/v1/concept?source=ciel/star?user=’jgichoya’ ` <br>
This will return a list of all concepts that are starred by the user jgichoya from a specific source (CIEL in this case) 
<br>
` GET /rest/v1/concept?collection={uid}/star?user=’jgichoya’ ` <br>
This will return a list of all concepts that are starred by the user jgichoya from a specific collection

***

### OUTPUT SAMPLES

Please review the [Source Sample](https://github.com/OpenConceptLab/oclapi/blob/master/samples/source.ciel.concept.1894.json) page  for an updated JSON sample of the GET COLLECTIONS request

```
{
	"concept": {
		"id": "ciel_1894",
		"concept_id": "1894",
		"uuid": "ciel_1894AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA",
		"url": "http://api.openconceptlab.org/rest/source/ciel/1894",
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
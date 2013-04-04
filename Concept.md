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

properties {          # All additional custom properties, possibly including:
  isSet
  setMembers
  setSiblings
  questions           # Or handle this as a mapping within the same source?
  answers             # Or handle this as a mapping within the same source?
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

~~## Concept Subresources~~

~~Mappings, stars, and comments for a concept may be accessed as a child resource of the concept.~~

### Concept Names

Below is a demonstration of how to access the concept names from the api

**URLs**

URL | Description 
--- | --- 
` GET /rest/v1/concept/{parentUuid}/name/{uuid} `  |	 Fetch by unique uuid
` GET /rest/v1/concept/{parentUuid}/name `  |	 Fetch all non-retired
` POST /rest/v1/concept/{parentUuid}/name ` |	 Create with properties in request
` POST /rest/v1/concept/{parentUuid}/name/{uuid} `  | Edit with given uuid, only modifying properties in request
` DELETE /rest/v1/concept/{parentUuid}/name/{uuid}?!purge ` |	 Retire/Void this object
` DELETE /rest/v1/concept/{parentUuid}/name/{uuid}?purge ` |	 Delete this object from the database

**Representations**

GET ref | GET default | GET full | POST create | POST update
--- | --- | --- | --- | --- 
uuid <br> display <br> links | uuid <br> display <br> links <br> name <br> locale <br> localePreferred <br> conceptNameType <br> resourceVersion | uuid <br> display <br> links <br> name <br> locale <br> localePreferred <br> conceptNameType <br> resourceVersion <br> auditInfo | name <br> locale <br> localePreferred <br> conceptNameType  | name <br> locale <br> localePreferred <br> conceptNameType

### Concept Descriptions

Below is a demonstration of how to access the concept descriptions from the api

**URLs**

URL | Description 
--- | --- 
` GET /rest/v1/concept/{parentUuid}/description/{uuid}` |	 Fetch by unique uuid
` GET /rest/v1/concept/{parentUuid}/description ` |	 Fetch all non-retired
` POST /rest/v1/concept/{parentUuid}/description ` |	 Create with properties in request
` POST /rest/v1/concept/{parentUuid}/description/{uuid}	` | Edit with given uuid, only modifying properties in request
` DELETE /rest/v1/concept/{parentUuid}/description/{uuid}?!purge ` |	 Retire/Void this object
` DELETE /rest/v1/concept/{parentUuid}/description/{uuid}?purge ` |	 Delete this object from the database

**Representations**

GET ref | GET default | GET full | POST create | POST update
--- | --- | --- | --- | --- 
uuid <br> display <br> links | uuid <br> display <br> links <br> description <br> locale <br> resourceVersion | uuid <br> links <br> description <br> locale <br> resourceVersion <br> auditInfo | description <br> locale | description <br> locale 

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
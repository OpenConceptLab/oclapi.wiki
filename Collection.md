# COLLECTIONS
Base URI : ` /rest/v1/collection `

A collection is a set of one or more concepts from any source, optionally including sort order, annotation, and other metadata.

### Core Properties

```
Id - the unique identifier for the collection
Uuid
url
name
description
createdOn
lastUpdated
active
owner
publicAccess
sharedUsers
concepts
annotation
properties

```

### URIs

URL | Description | Error Code
--- | --- | ---
GET rest/v1/collection | Shows all active collections in the system(Default Pages=100) | OK / Success <br> Not Found
PUT rest/v1/collection{uid} | Updates a component of an active collection specified by the uid | OK / Success <br> Not Found
DELETE rest/v1/collection/{uid}  | Deletes a collection specified by the uid | OK / Success <br> Not Found
POST rest/v1/collection | Creates a new collection to the OCL stack. <br> The message must have a name for the source as a minimum | OK / Success <br> Not Found <br> Duplicate

### Parameters
**FILTER**
One can filter the results returned by passing in the following parameters
* Name of collection e.g. <br>
` GET rest/v1/collection/?name=’Community Antenatal Care Rwanda’ `
* activeStatus : In cases of retired collections then you may want to display these collections by passing a FALSE value to the activeStatus parameter as shown <br>
` GET rest/v1/collection/?activeStatus=”FALSE’ `
* To specify the date of update <br>
` GET rest/v1/collection/?lastupdated>’12/12/2012’ ` Pass in a date parameter in the format of dd/mm/yyyy

**SORTING**
One can sort the results based on a single field
* sortAsc - sort ascending
* sortDesc - sort descending <br>
` GET rest/v1/collection/?sortAsc={property1} `

**COUNT** 
Limits the number of results to return <br>
` GET rest/v1/collection/?count=20 `

**PARTIAL RESPONSE**
One can use fields property to limit the fields that are returned in the response e.g. <br>
` GET rest/v1/collection/?fields=id,name,description,owner `

### Representations
The following table summarizes the collection representations returned as default and full REST calls. Annotations and comments are returned on full representations

Default | Full 
--- | --- 
id <br> uuid <br> url <br> name <br> description <br> createdOn <br> lastUpdated <br> active <br> owner <br> publicAccess - {"none"/"view"/"edit"} <br> sharedUsers - { [uid]:[accessType={"view"/"edit"}], ... } <br> concepts | id <br> uuid <br> url <br> name <br> description <br> createdOn <br> lastUpdated <br> active <br> owner <br> publicAccess - {"none"/"view"/"edit"} <br> sharedUsers - { [uid]:[accessType={"view"/"edit"}], ... } <br> concepts <br> annotations <br> comments

### Output Samples

Please review the [Source Sample](https://github.com/OpenConceptLab/oclapi/blob/master/samples/collection.json) page  for an updated JSON sample of the GET COLLECTIONS request

```
{
	"collection": {
		"id": "1234",
		"uuid": "99j398736mdu4V2AEB3GfB98a",
		"url": "http://api.openconceptlab.org/rest/collection/99j398736mdu4V2AEB3GfB98a",
		"name": "Community Antenatal Care Rwanda",
		"description": "Based on the Rwanda RapidSMS program",
		"createdOn": "2012-11-15 15:03:01",
		"lastUpdated": "2013-01-01 09:45:22",
		"active": "true",
		"owner": "paynejd",
		"publicAccess": "none",
		"sharedUsers": [
			{
				"uid": "mfreytsis",
				"access": "view",
			},
			{
				"uid": "jdoe",
				"access": "edit",
			}
		],
		"concepts": [
			"ciel_7128",
			"ciel_122635",
			"pih_3",
			"ampath_1000"
		],
		"annotations": {
			"ciel_7128": [
				{
					"uid":"paynejd",
					"value": "Annotation for concept 7128 is kickin it yo",
				},
			],
			"pih_3": [
				{
					"uid":"mfreytsis",
					"value":"anemia annotation"
				}
			]
		},
		"properties": {
			"externalResources": [
				{
					"type": "report",
					"url": "http://url/to/external/resource"
				}
			]
		}
	}
}

```
 
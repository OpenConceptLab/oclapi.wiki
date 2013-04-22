### Mapping
Mapping is at the core of OCL in operationalising terminologies and make them functional. For example how does organisation A share data with organisation B ? In the strict sense of mapping , the interface concepts are mapped to reference terminologies eg AMPATH dictionary mapped to SNOMED CT. the CIEL dictionary is the defacto of mapping for OCL and for the larger OMRS community.

The use cases for OCL map be an implementing organisation that is keen on mapping their concepts to other organisations as well as standardized terminologies. For reference terminologies, they are normalized to show direct and inverse mappings as well the position of the current concept in the terminology tree.An example mapping request for LOINC to a local laboratory system would contain
* Lab’s unique order/result code that will be used for mapping
* Orderable test/result name
* Orderable test/result long description
* An indicator if the test is for an order, a result or both
* Panel indicator
* Specimen type/source
* Unit of measure
* Test method
* Result data type (numeric, alpha, alphanumeric)

OCL does not support this granular level of mapping (for which there are other better tools like RELMA for matching ) OCL will allow to retrieve the reference mappings with their inverse mappings too. Moreover, an organisation can retrieve information about how a concept is mapped from all sources available to OCL.

Mapping API resource aids in accessing the Mapping resource (which are both direct and reverse mappings for a concept)

**URI:** `/rest/v1/mapping`

#### Mapping Core Properties
```
uuid
display
name
conceptSource #adopted from the top level resource in OCL called SOURCE
   +uuid
   +sourceId
   +id
   +star
   +isEditable
   +dateReleased
   +lastUpdated
   +dateCreated
   +type
   +abbreviation
   +display
   +name
   +locale
   +preferredLocale
   +description
   +hl7code
   +retired
   +url
   +resourceVersion
   +internalVersionNumber
   +userIds
mapType
mapCode
```

### Representations


#### Mapping URIs

URL | Description | Response Code
--- | --- | ---
`GET rest/v1/mapping?concept=123` | Get all mappings for the specified concept | OK / Success <br> Not Found
`GET /rest/v1/mapping?source=loinc` | Get all Loinc mappings for the concept | OK / Success <br> Not Found
`GET /rest/v1/mapping?concept=123&maptype={mapType}` | Get all mappings of specified map type for concept identified by id 123 | OK / Success <br> Not Found
`POST rest/v1/mapping?concept=123` | Creates new mapping for the specified concept; Message body must contain the source, map type, and map code | OK / Success <br> Not Found <br> Duplicate
`DELETE rest/v1/mapping?concept=123` | Deletes mapping identified by the source and mapCode in the message body | OK / Success <br> Not Found

The above modeling assumes that a mapping does not have a `uuid` and does not support `PUT`.

### Sample Output


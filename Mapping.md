### Mapping

**URI:** `/rest/v1/mapping`

Mapping resource aids in accessing the Mapping resource (which are both direct and reverse mappings for a concept)

#### Mapping Core Properties
```
source
mapType
mapCode
```

#### Mapping URIs

URL | Description | Response Code
--- | --- | ---
`GET rest/v1/mapping?concept=123` | Get all mappings for the specified concept | OK / Success <br> Not Found
`GET /rest/v1/mapping?source=loinc` | Get all Loinc mappings for the concept | OK / Success <br> Not Found
`GET /rest/v1/mapping?concept=123&maptype={mapType}` | Get all mappings of specified map type for concept identified by id 123 | OK / Success <br> Not Found
`POST rest/v1/mapping?concept=123` | Creates new mapping for the specified concept; Message body must contain the source, map type, and map code | OK / Success <br> Not Found <br> Duplicate
`DELETE rest/v1/mapping?concept=123` | Deletes mapping identified by the source and mapCode in the message body | OK / Success <br> Not Found

The above modeling assumes that a mapping does not have a `uuid` and does not support `PUT`.





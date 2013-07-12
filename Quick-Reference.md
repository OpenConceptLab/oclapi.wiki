**API Endpoint:** http://www.openconceptlab.org/rest/v1

NOTE: ~~Crossed-out~~ items will not be included in the initial prototype of the OCL API, but are planned for future versions.

URI | Description
--- | ---
**sources** |
`GET` /sources | Retrieve all sources
`GET` /sources?q=icd | Search sources
`GET` /sources/ampath | Retrieve source by short-code
`GET` /sources/1234-5678-9012-3456 | Retrieve source by UUID
`POST` /sources | Create new source
`POST` /sources/ampath | Partial update of specified source (can also use UUID)
`PUT` /sources/ampath | Full update of specified source (can also use UUID)
`DELETE` /sources/ampath | Delete specified source (can also use UUID)
**concepts** | 
`GET` /concepts | Retrieve all concepts across all sources
`GET` /concepts?q=cough | Search concepts across all sources
`GET` /concepts?q=cough&class=Diagnosis | Search concepts with filter across all sources
`GET` /concepts?collections=1234-5678-9012-3456 | Retrieve all concepts in a collection
`GET` ~~/concepts/1234-5678-9012-3456~~ | ~~Retrieve one concept by global OCL UUID~~
`GET` /sources/snomed/concepts/12845003 | Retrieve one concept by source's internal ID
`POST` /sources/my-source/concepts | Create a new concept (NOTE: If ID not automatically assigned, then the ID is required here)
`POST` /sources/my-source/concepts/1234abcd | Partial update of specified concept
`PUT` /sources/my-source/concepts/1234abcd | Full update of specified concept
`DELETE` /sources/my-source/concepts/1234abcd | Delete the specified concept
**collections** | (NOTE: Collections may also support short-codes)
`GET` /collections | Retrieve all collections
`GET` /collections?q=antenatal | Search collections
`GET` /collections?owner=johndoe | Get collections with filter
`GET` /collections?concept=ciel:105949 | Search collections by concept
`POST` /collections | Create new collection
`POST` /collections/1234-5678-9012-3456 | Partial update of specified collection
`PUT` /collections/1234-5678-9012-3456 | Full update of specified collection
`DELETE` /collections/1234-5678-9012-3456 | Delete specified collection
**mappings** | 
`GET` /mappings | Retrieve all concept mappings
`GET` /mappings?concept=snomed:12845003 | Retrieve mappings **FROM** or **TO** a concept
`GET` /mappings?conceptA=ciel:105949 | Retrieve mappings originating **FROM** a concept
`GET` /mappings?conceptB=snomed:12845003 | Retrieve mappings pointing **TO** a concept
`GET` /mappings?concept=ciel:105949,snomed:12845003 | Retrieve mappings in any direction between 2 concepts
`GET` /mappings?conceptA=ciel:105949&conceptB=snomed:12845003 | Retrieve mappings from a specified concept to a specified concept
`POST` /mappings | Create new mapping
`POST` /mappings/1234-5678-9012-3456 | Partial update of the specified mapping
`PUT` /mappings/1234-5678-9012-3456 | Full update of the specified mapping
`DELETE` /mappings/1234-5678-9012-3456 | Delete the specified mapping by UUID
**maptypes** | (NOTE: Maptypes may support short-codes)
`GET` /maptypes | Retrieve all mapping types (e.g. "SAME AS")
`GET` /maptypes?q=narrow | Search mapping types
`GET` /maptypes?source=ciel | Filter mapping types by source
`GET` /maptypes/SameAs | Get mapping type by short-code
`GET` /maptypes/1234-5678-9012-3456 | Get mapping type by UUID
`POST` /maptypes | Create new mapping type
`POST` /maptypes/SameAs | Partial update of specified mapping type by short-code
`PUT` /maptypes/SameAs | Full update of specified mapping type by short-code
`DELETE` /maptypes/SameAs | Delete specified mapping type by short-code
**classes** | (NOTE: Classes may support short-codes)
`GET` /classes | Retrieve all classes
`GET` /classes?q=diagnosis | Search classes
`GET` /classes?source=ciel | Filter classes by source
`GET` /classes/Diagnosis | Get class by short-code
`GET` /classes/1234-5678-9012-3456 | Get class by UUID
`POST` /classes | Create new class
`POST` /classes/Diagnosis | Partial update of specified class by short-code
`PUT` /classes/Diagnosis | Full update of specified class by short-code
`DELETE` /classes/Diagnosis | Delete specified class by short-code
**datatypes** | (NOTE: Datatypes may support short-codes)
`GET` /datatypes | Retrieve all datatypes
`GET` /datatypes?q=number | Search datatypes
`GET` /datatypes?source=ciel | Filter datatypes by source
`GET` /datatypes/Numeric | Get datatype by short-code
`GET` /datatypes/1234-5678-9012-3456 | Get datatype by UUID
`POST` /datatypes | Create new datatype
`POST` /datatypes/Numeric | Partial update of specified datatype by short-code
`PUT` /datatypes/Numeric | Full update of specified datatype by short-code
`DELETE` /datatypes/Numeric | Delete specified datatype by short-code
**stars**  | 
`GET` /stars | Get all stars
`GET` /stars?user=johndoe | Get all stars for a user
`GET` /stars?resourceType=concept | Filter based on resource type. Supported types are "concept", "source", and "collection"
`GET` /stars?resourceUuid=1234-5678-9012-3456 | Get all stars for a resource (NOTE: This will not work!)
`POST` /stars | Create new star
`DELETE` /stars/ABCD-EFGH-IJKL-MNOP | Delete a star
**users** | 
`GET` /users | Retrieve all users
`GET` /users?q=john | Search users
`GET` /users/johndoe | Get specified user by username (preferred)
`GET` /users/1234-5678-9012-3456 | Get specified user by UUID (non-preferred)
`POST` /users | Create new user
`POST` /users/johndoe | Partial update of user
`PUT` /users/johndoe | Full update of user
`DELETE` /users/johndoe | Delete user

##Other Functionality##

Function | URI | Description
--- | --- | ---
View Catalog |`GET` /catalog | Retrieve a list of all supported resources
List Resource Features | `GET` /catalog/collections | List supported verbs and attributes of a resource
Pagination | `GET` /concepts?q=blood&count=15&startIndex=30 | Control which and how many results are shown (Default: count=50, startIndex=0)
Format | `GET` /concepts?q=blood&format=csv | Supported formats are 'json' (default), 'csv'. More may be added in the future
Sort Ascending | `GET` /concepts?q=blood&sortAsc=class | Sort by the specified field in ascending order (see the resource documentation for supported fields)
Sort Descending | `GET` /concepts?q=blood&sortDesc=display | Sort by the specified field in descending order (see the resource documentation for supported fields)
Updated Since | `GET` /concepts?source=ciel&updatedSince=2011-11-16T14:26:15Z
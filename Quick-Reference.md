**API Endpoint:** http://www.openconceptlab.org/rest/v1

Resource | URI | Description
--- | --- | ---
**sources** | `GET` /sources | Retrieve all sources
 | `GET` /sources?q=icd | Search sources
 | `GET` /sources/snomed | Retrieve source by short-code
 | `GET` /sources/1234-5678-9012-3456 | Retrieve source by UUID
**concepts** | `GET` /concepts | Retrieve all concepts
 | `GET` /concepts?q=cough | Search concepts across all sources
 | `GET` /concepts?q=cough&class=Diagnosis | Search concepts with filter
 | `GET` /concepts?collections=1234-5678-9012-3456 | Retrieve concepts in a collection
 | `GET` /sources/snomed/concepts/12845003 | Retrieve one concept by SNOMED ID
 | `GET` /sources/snomed/concepts/1234-5678-9012-3456 | Retrieve one concept by UUID
**collections** | `GET` /collections | Retrieve all collections
 | `GET` /collections?q=antenatal | Search collections
 | `GET` /collections?q=antenatal&owner=johndoe | Search collections with filter
 | `GET` /collections?concept=1234-5678-9012-3456 | Search collections by concept
**mappings** | `GET` /mappings | Retrieve all concept mappings
 | `GET` /mappings?concept=1234-5678-9012-3456 | Retrieve mappings from or to a concept
 | `GET` /mappings?concept=1234-5678-9012-3456,ABCD-EFGH-IJKL-MNOP | Retrieve mappings between 2 concepts
**maptypes** | `GET` /maptypes | Retrieve all mapping types (e.g. "SAME AS")
 | `GET` /maptypes?q=narrow | Search mapping types
**classes** | `GET` /classes | Retrieve all classes
 | `GET` /classes?q=diagnosis | Search classes
**datatypes** | `GET` /datatypes | Retrieve all datatypes
 | `GET` /datatypes?q=number | Search datatypes
**stars**  | `GET` /stars | Get all stars
 | `GET` /stars?user=johndoe | Get all stars for a user
 | `GET` /stars?resourceUuid=1234-5678-9012-3456 | Get all stars for a resource
 | `POST` /stars <br> Body content: { "resourceType":"concept", "resourceUuid":"1234-5678-9012-3456", "username": "johndoe" } | Create new star
 | `DELETE` /stars/ABCD-EFGH-IJKL-MNOP | Delete a star
**users** | `GET` /users | Get all users
 | `GET`

##Other Functionality##

Function | URI | Description
--- | --- | ---
View Catalog | `GET` /catalog | Retrieve a list of all supported resources
List Resource Features | `GET` /catalog/collections | List supported verbs and attributes of a resource
Pagination | `GET` /concepts?q=blood&count=15&startIndex=30
Format | `GET` /concepts?q=blood&format=csv | Supported formats are 'json' (default), 'csv'. More may be added in the future
Sort Ascending | `GET` /concepts?q=blood&sortAsc=class
Sort Descending | `GET` /concepts?q=blood&sortDesc=display
Updated Since | `GET` /concepts?source=ciel&updatedSince=2011-11-16T14:26:15Z

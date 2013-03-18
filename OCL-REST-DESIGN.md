This is a summary of various steps we have undertaken for designing the OCL REST Webservices

We started with a low level version available here: 
[Rough Draft of Proposed API design](https://github.com/OpenConceptLab/oclweb/wiki/API-Documentation)

***
Payne Jon redesigned a different version here with new end Points

### **API endpoints:**

1. `api.openconceptlab.org/rest/  `     # apelon is included here  
2. ` api.openconceptlab.org/search/ `    # direct solr access  
3. `api.openconceptlab.org/openmrs/ `   # direct omrs access using web services module and metadata sharing module

### OCL REST TOP LEVEL RESOURCES
For the **OCL(OpenConceptLab) REST API** these are the top level resources. <br>
* ` /rest/v1/source `      #dictionaries and map sources
* ` /rest/v1/collection `
* ` /rest/v1/user `
* ` /rest/v1/class `
* ` /rest/v1/datatype `
* ` /rest/v1/maptype `    ["same as", "narrower than" - defines relationship between a concept & a reference term]
* ` /rest/v1/dashboard `
* ` /rest/v1/indicators `

### OCL REST SUB RESOURCES
* **concept** - is a sub resource of source <br>
 eg ` /rest/v1/source/ciel/concept `
* **star** - is a sub resource of collections and concept <br>
eg ` /rest/v1/source/ciel/concept/star ` Stars are selected or not selected and have a property of count  <br>
  or ` /rest/v1/collection/star ` 
* **comment/annotation** - are sub resources of collections and concept <br>
 eg` /rest/v1/source/ciel/concept/comment `  <br>
 or ` /rest/v1/collection/comment ` 
* **map** -is a sub resource of concept <br>
 eg ` /rest/v1/source/ciel/concept/map `

**Documentation should include:**

1. Authentication method w/ examples
2. HTTP methods used
3. Enumeration of resources and HTTP methods for each

* Dictionaries - GET, POST, PUT, DELETE
* Concepts - GET, POST, PUT, DELETE
* Collections - GET, POST, PUT, DELETE
* MapSources - GET, POST, PUT, DELETE
* ConceptMapTypes - GET, POST, PUT, DELETE
* Classes - GET, POST, PUT, DELETE
* Datatypes - GET, POST, PUT, DELETE
* Users - GET, POST, PUT, DELETE
* Stars
* Comments

***

**Accessing concepts/from a dictionary or map source:**

**_METHOD 1: Follows OMRS data model_**

> /rest/dictionary                                   # get/search all dictionaries

>  /rest/dictionary/ciel                             # get attributes of CIEL

>  /rest/dictionary/ciel/concept                # get/search all CIEL concepts 

>  /rest/dictionary/ciel/concept/3949        # get attributes of concept

 OR <br>
> /rest/mapsource                                 # get/search all map sources

> /rest/mapsource/loinc                         # get attributes of loinc map source

> /rest/mapsource/loinc/concept            # get/search all loinc concepts

> /rest/mapsource/loinc/concpet/1234    # get attributes of specific loinc concept

**Note**: The loinc call above would need to pull information from all dictionaries in OpenMRS  (because all of them may have mappings to loinc) and from Apelon which contains the definition for the loinc code (keep in mind that not all map sources will have info in apelon)

**_METHOD 2: Normalizes the data models_**

> /rest/source                                         # get/search all sources

> /rest/source/ciel                                   # get attributes of ceil

> /rest/source/ciel/concept                      # get/search all CIEL concepts

> /rest/source/ciel/concept/12345            # get attributes of concept

> /rest/source/pih/concept/123

> /rest/source/loinc/concept/19493

> /rest/source/snomed-ct/concept/199403

> /rest/source/icd-9/concept/A143.9

> /rest/source/icd-10/concept/M12.4

**Note**: I like this modeling much better, but still need to clear up how to unify the information stored in openmrs and apelon for mapping sources

**Collections**

> /rest/collection                                   # get/search all collections

> /rest/collection/1234                           # get attributes of collection

> /rest/collection/1234/concept              # get URIs of all concepts in the collection

**Note**:  Not sure I like the idea of having to do 2 requests to grab the contents of a collection. Only straightforward way to update a concept is to post the entire contents, unless posting something like the following (but this is inconsistent with the above modeling):

     POST /rest/collection/1234/concept/ciel-5678

**Collections - Access through Concept Resource**

> GET /rest/source/ciel/concept/1234/collections          # return collection URIs of which concept is a member

> GET /rest/source/ciel/concept?collection=1234            # return concepts that are members of a collection

**Mappings**

**_METHOD 1: Treat mapping sources as a sub-type of mapping_**

> /rest/source/ciel/concept/1234/mapping                                       # get/search all mappings for the concept

> /rest/source/ciel/concept/1234/mapping/loinc                               # get all loinc mappings for the concept

> /rest/source/ciel/concept/1234/mapping/loinc?maptype=[type]       # get loinc mappings of specified type

> /rest/source/loinc/concept/12345-6/mapping                           # get/search all inverse mappings

> /rest/source/loinc/concept/12345-6/mapping/ciel                     # get all inverse mappings for ciel

> /rest/source/loinc/concept/12345-6/mapping/ciel?maptype=[type]   # get ciel inverse mappings of specified type

**_METHOD 2: No sub-types, just filter mappings with a parameter_**

> /rest/source/ciel/concept/1234/mapping                          # get/search all mappings for the concept

> /rest/source/ciel/concept/1234/mapping?source=[source]              # get/search mappings within specific source

**Stars and Comments**
Stars and comments need to be accessed using a user account

**_METHOD 1: User as top-level resource to access stars_**

> /rest/user/[user-id-or-access-key]/star                                   # get starred concepts

> /rest/user/[user-id-or-access-key]/star

_**METHOD 2: User as a parameter**_

> /rest/source/ciel/concept/1234/star?key=[user-access-key]

**Concept**

Concept is not a top-level resource in the above modeling - must use Search API Service above, or go through the specific source/collection

**Classes / Datatypes / ConceptMapTypes**

These just follow the OMRS data model (only GETs are allowed)

> GET /rest/users/paynejd/star

> POST /rest/users/paynejd/star/3939 (???)
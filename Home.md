Welcome to the oclapi wiki!

## RESTful API DESIGN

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
* ` /rest/v1/concept `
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

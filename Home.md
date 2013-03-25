## RESTful API Design

This is a summary of various steps we have undertaken for designing the Open Concept Lab REST Webservices

We started with a low level version available here: 
[Rough Draft of Proposed API design](https://github.com/OpenConceptLab/oclweb/wiki/API-Documentation)

***

Jon Payne redesigned a different version here with the following End Points:

### API Endpoints:

1. `api.openconceptlab.org/rest/` - Note that access to terms stored in Apelon also occurs here
2. `api.openconceptlab.org/search/` - Direct Solr API access
3. `api.openconceptlab.org/openmrs/` - Direct OpenMRS access using REST API and metadata sharing modules

### OCL REST Top-level Resources
For the **OCL(OpenConceptLab) REST API** these are the top level resources. <br>
* `/rest/v1/source ` - Any source of concepts/terms/indicators (OpenMRS dictionary, reference dictionary e.g. ICD-10 or SNOMED, indicator repository e.g. WHO Indicator and Measurement Registry)
* ` /rest/v1/collection ` - Concept subsets
* ` /rest/v1/concept ` - Access to all concepts/terms/indicators regardless of source
* ` /rest/v1/class ` - Concept classes (e.g. symptom, finding, procedure, drug, diagnosis, etc.)
* ` /rest/v1/datatype ` - Concept datatypes (e.g. numeric, text, coded, percentage, etc.)
* ` /rest/v1/maptype ` - Defines relationship between two concepts/terms (e.g. "same as", "narrower than")
* ` /rest/v1/resource ` - Access to resources in the repository, such as a dashboard, report, pdf, etc.
* ` /rest/v1/user ` - OCL user (NOTE: Not clear if this needs to exist as a resource)

### OCL REST Subresources
* **star** - is a subresource of collections and concept <br>
 Stars are selected or not selected and have a property of count <br>
 e.g. ` /rest/v1/concept/[conceptid]/star ` and ` /rest/v1/collection/[collectionid]/star `
* **comment** - are subresources of collections and concept <br>
 e.g. ` /rest/v1/concept/[conceptid]/comment ` and ` /rest/v1/collection/[collectionid]/comment `
* **map** -is a subresource of concept <br>
 e.g. ` /rest/v1/concept/[conceptid]/map `

#### ~~Removed~~

* ` /rest/v1/dashboard ` - moved under /rest/v1/resource
* ` /rest/v1/indicators ` - moved under /rest/v1/concept
* **concept** - is a sub resource of source (e.g. ` /rest/v1/source/ciel/concept `) - this is a top-level resource, so it was removed from Subresources

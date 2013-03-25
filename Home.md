## RESTful API Design

This is a summary of various steps we have undertaken for designing the Open Concept Lab REST Webservices

We started with a low level version available here: 
[Rough Draft of Proposed API design](https://github.com/OpenConceptLab/oclweb/wiki/API-Documentation)

***

Jon Payne redesigned a different version here with the following end points:

### API End Points:

1. `api.openconceptlab.org/rest/` - Note that access to terms stored in Apelon also occurs here
2. `api.openconceptlab.org/search/` - Direct Solr API access
3. `api.openconceptlab.org/openmrs/` - Direct OpenMRS access using REST API and metadata sharing modules

### OCL REST Resources
For the **OCL(OpenConceptLab) REST API** these are the top level resources. <br>
* `/rest/v1/class` - Concept classes (e.g. symptom, finding, procedure, drug, diagnosis, etc.)
* `/rest/v1/collection` - Concept subsets
* `/rest/v1/concept` - Access to all concepts/terms/indicators regardless of source
    * `/rest/v1/concept/[conceptid]/description`
    * `/rest/v1/concept/[conceptid]/name`
    * `/rest/v1/concept/[conceptid]/mapping`
* `/rest/v1/datatype` - Concept datatypes (e.g. numeric, text, coded, percentage, etc.)
* `/rest/v1/maptype` - Defines relationship between two concepts/terms (e.g. "same as", "narrower than")
* `/rest/v1/resource` - Access to resources in the repository, such as a dashboard, report, pdf, etc.
* `/rest/v1/source` - Any source of concepts/terms/indicators (OpenMRS dictionary, reference dictionary e.g. ICD-10 or SNOMED, indicator repository e.g. WHO Indicator and Measurement Registry)
* `/rest/v1/user` - OCL user

### OCL REST Subresources
* **star** - Stars are subresources of collections and concepts. These are set per user. Request the star count using `GET /rest/v1/concept/[conceptid]/star`. `POST` or `DELETE` a star for a particular user with the user ID as the body:

```
POST /rest/v1/concept/[conceptid]/star
Body content:
{"uid": "jdoe"}
```

* **comment** - Comments are subresources of collections and concepts. These are set per user. <br>
 e.g. ` /rest/v1/concept/[conceptid]/comment ` and ` /rest/v1/collection/[collectionid]/comment `

#### ~~Removed~~

* ~~/rest/v1/dashboard~~ - moved under /rest/v1/resource
* ~~/rest/v1/indicators~~ - moved under /rest/v1/concept
* ~~**concept** - is a sub resource of source (e.g. ` /rest/v1/source/ciel/concept `) - this is a top-level resource, so it was removed from Subresources~~
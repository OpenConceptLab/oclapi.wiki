### Overview

The API exposes a representation of a  `datatype` resource that describes concepts in various sources. Examples are numeric, date, coded datatypes that are important in communication of medical data (eg using HL7) and in validating data entry fields to promote data quality eg a date field with the datatype of date can only accept dates during data entry

**URI :** `/rest/v1/datatype`

### Core Properties

```
uuid
url
display          # Preferred display name based on current locale
displayLocale
names            # All names, synonyms for different locales
descriptions     # All description for different locales
sources          # Indicates sources in which datatype is used
retired
properties
links
auditInfo
    creator       # username
    dateCreated   # datetime
    changedBy     # username
    dateChanged   # datetime
resourceVersion

```

### Representations
GET ref | GET Default | GET full | POST create | POST update
--- | --- | --- | --- | --- |
uuid  <br> url <br> display | uuid <br> url <br> display <br> displayLocale <br> names <br> descriptions <br> sources <br> retired <br> properties <br> links <br> resourceVersion |  uuid <br> url <br> display <br> displayLocale <br> names <br> descriptions <br> sources <br> retired <br> properties <br> links <br> resourceVersion <br> auditInfo | name <br> description | name <br> description

### URIs
URL | Description | Response Code
--- | --- | ---
`GET /rest/v1/datatype` | Get/search active datatypes within the CIEL dictionary  | OK / Success <br> Not Found
`GET /rest/v1/datatype?source={sourceUuid}` | Get/search active datatypes in the specified source | OK / Success <br> Not Found
`GET /rest/v1/datatype/{uuid}` | Fetch the datatype specified by uuid in the default dictionary | OK / Success <br> Not Found
`POST /rest/v1/datatype/` | Creates a new datatype within the CIEL dictioanry <br> The message must have a name as a minimum | OK / Success <br> Not Found <br> Duplicate
`POST /rest/v1/datatype/?source={sourceUuid}` | Creates a new datatype within the specified source <br> The message must have a name as a minimum | OK / Success <br> Not Found <br> Duplicate
`PUT /rest/v1/datatype/{uuid}` | Updates the specified datatype within the default CIEL dictionary | OK / Success <br> Not Found
`PUT /rest/v1/datatype/{uuid}?source={sourceUuid}` | Updates the specified datatype within the specified source | OK / Success <br> Not Found
`DELETE /rest/v1/datatype/{uuid}?!purge` | Retire/Void a datatype specified by the uid within the CIEL dictionary | OK / Success <br> Not Found
`DELETE /rest/v1/datatype/{uuid}?!purge&source={sourceUuid}` | Retire/Void a datatype specified by the uid within  the specified source | OK / Success <br> Not Found
`DELETE /rest/v1/datatype/{uuid}?purge`  | Delete a datatype specified by the uid | OK / Success <br> Not Found
`DELETE /rest/v1/datatype/{uuid}?purge&source={sourceUuid}`  | Delete a datatype specified by the uid in the source specified by the uuid | OK / Success <br> Not Found

### Output Samples

Example of a generic call ` /rest/v1/datatype ` (from the CIEL dictionary)
```
{
    "results": [
        {
            "uuid": "8d4a4488-c2cc-11de-8d13-0010c6dffd0f",
            "display": "Numeric",
            "links": [
                {
                    "uri": "/rest/v1/datatype/8d4a4488-c2cc-11de-8d13-0010c6dffd0f",  #do we return the url with the source /rest/v1/datatype?source1234/8d4a4488-c2cc-11de-8d13-0010c6dffd0f}
                    "rel": "self"
                }
            ]
        },
        {
            "uuid": "8d4a48b6-c2cc-11de-8d13-0010c6dffd0f",
            "display": "Coded",
            "links": [
                {
                    "uri": "/rest/v1/datatype/8d4a48b6-c2cc-11de-8d13-0010c6dffd0f",
                    "rel": "self"
                }
            ]
        },
        {
            "uuid": "8d4a4ab4-c2cc-11de-8d13-0010c6dffd0f",
            "display": "Text",
            "links": [
                {
                    "uri": "/rest/v1/datatype/8d4a4ab4-c2cc-11de-8d13-0010c6dffd0f",
                    "rel": "self"
                }
            ]
        },
        {
            "uuid": "8d4a4c94-c2cc-11de-8d13-0010c6dffd0f",
            "display": "N/A",
            "links": [
                {
                    "uri": "/rest/v1/datatype/8d4a4c94-c2cc-11de-8d13-0010c6dffd0f",
                    "rel": "self"
                }
            ]
        },
        {
            "uuid": "8d4a4e74-c2cc-11de-8d13-0010c6dffd0f",
            "display": "Document",
            "links": [
                {
                    "uri": "/rest/v1/datatype/8d4a4e74-c2cc-11de-8d13-0010c6dffd0f",
                    "rel": "self"
                }
            ]
        },
        {
            "uuid": "8d4a505e-c2cc-11de-8d13-0010c6dffd0f",
            "display": "Date",
            "links": [
                {
                    "uri": "/rest/v1/datatype/8d4a505e-c2cc-11de-8d13-0010c6dffd0f",
                    "rel": "self"
                }
            ]
        },
        {
            "uuid": "8d4a591e-c2cc-11de-8d13-0010c6dffd0f",
            "display": "Time",
            "links": [
                {
                    "uri": "/rest/v1/datatype/8d4a591e-c2cc-11de-8d13-0010c6dffd0f",
                    "rel": "self"
                }
            ]
        },
        {
            "uuid": "8d4a5af4-c2cc-11de-8d13-0010c6dffd0f",
            "display": "Datetime",
            "links": [
                {
                    "uri": "rest/v1/datatype/8d4a5af4-c2cc-11de-8d13-0010c6dffd0f",
                    "rel": "self"
                }
            ]
        },
        {
            "uuid": "8d4a5cca-c2cc-11de-8d13-0010c6dffd0f",
            "display": "Boolean",
            "links": [
                {
                    "uri": "/rest/v1/datatype/8d4a5cca-c2cc-11de-8d13-0010c6dffd0f",
                    "rel": "self"
                }
            ]
        },
        {
            "uuid": "8d4a5e96-c2cc-11de-8d13-0010c6dffd0f",
            "display": "Rule",
            "links": [
                {
                    "uri": "/rest/v1/datatype/8d4a5e96-c2cc-11de-8d13-0010c6dffd0f",
                    "rel": "self"
                }
            ]
        },
        {
            "uuid": "8d4a606c-c2cc-11de-8d13-0010c6dffd0f",
            "display": "Structured Numeric",
            "links": [
                {
                    "uri": "/rest/v1/datatype/8d4a606c-c2cc-11de-8d13-0010c6dffd0f",
                    "rel": "self"
                }
            ]
        },
        {
            "uuid": "8d4a6242-c2cc-11de-8d13-0010c6dffd0f",
            "display": "Complex",
            "links": [
                {
                    "uri": "/rest/v1/datatype/8d4a6242-c2cc-11de-8d13-0010c6dffd0f",
                    "rel": "self"
                }
            ]
        }
    ]
}

```

Example of a full datatype JSON representation

```
"datatype": [
        {
            "uuid": "8d4a4488-c2cc-11de-8d13-0010c6dffd0f",
            "url": "http://www.openconceptlab.org/api/rest/v1/datatype/8d492ee0-c2cc-11de-8d13-0010c6dffd0f",
            "display": "Numeric",
            "displayLocale" : "en" ,
            "names": [   
                  { "name": "Numeric",
                    "locale": "en",
                    "preferred": "True"
                  },
                  {
                     "name": "NM",
                     "locale": "en",
                     "preferred": "False"
                  }
             ],
            "descriptions": [
                  { "description": "Numeric value, including integer or float (e.g., creatinine, weight)",
                    "locale" "en",
                    "preferred": "True"
                  }
             ],
            "sources": [
                  { "uuid" : "{uuid}",
                    "name" : "ciel" ,
                    "link" : "rest/v1/source/{cieluuid}"
                  }, 
                 { "uuid" : "{uuid}",
                   "name" : "pih" ,
                   "link" : "rest/v1/source/{pihuuid}"
                 }
            ],           
            "retired": false,
            "properties": [
                  "hl7Abbreviation": "NM",
                  "openmrsResourceVersion": "1.8"
             ],
            "links": [
                {
                    "uri": "http://www.openconceptlab.org/api/rest/v1/datatype/8d4a4488-c2cc-11de-8d13-0010c6dffd0f",
                    "rel": "self"
                }
            ],
            "auditInfo": [
                {
                    "creator": "admin",
                    "dateCreated": "2005-02-17T00:00:00.000+0300",
                    "changedBy": null,
                    "dateChanged": null
                }
             ],
            "resourceVersion": "1.2"
        }
]
```

### Normalization across Sources

Datatypes are used at very granular level on concepts as properties. Data types are best represented by reviewing the HL7 data types summarized below 

```

Alphanumeric	  
    ST	 String
    TX	 Text data
    FT	 Formatted text
Numerical	  
    CQ	 Composite quantity with units
    MO	 Money
    NM	 Numeric
    SI	 Sequence ID
    SN	 Structured numeric
Identifier	  
    ID	 Coded values for HL7 tables
    IS	 Coded values for user-defined tables
    HD	 Hierarchic designator
    EI	 Entity identifier
    RP	 Reference pointer
    PL	 Person location
    PT	 Processing type
Date/Time	  
    DT	 Date
    TM	 Time
    TS	 Time stamp
Code Values	  
    CE	 Coded element
    CF	 Coded element with formatted values
    CK	 Composite ID with check digit
    CN	 Composite ID number and name
    CX	 Extended composite ID with check digit
    XCN	 Extended composite ID number and name
Generic	  
    CM	 Composite
Demographics	  
    AD	 Address
    PN	 Person name
    TN	 Telephone number
    XAD	 Extended address
    XPN	 Extended person name
    XON	 Extended composite name and ID number for organizations
    XTN	 Extended telecommunications number
Specialty/Chapter specific	  
    CD	 Channel definition
    MA	 Multiplexed array
    NA	 Numeric array
    ED	 Encapsulated data
    CP	 Composite price
    FC	 Financial class
Extended Queries	  
    QSC	 Query selection criteria
    QIP	 Query input parameter list
    RCD	 Row column definition
Master Files	  
   DLN	 Driver’s license number
   JCC	 Job code/class
   VH	 Visiting hours
Medical Records/Info Mgmt	  
   PPN	 Performing person time stamp
Time Series	  
   DR	 Date/time range
   RI	 Repeat interval
   SCV	 Scheduling class value pair
   TQ	 Timing/quantity
- See more at: http://www.corepointhealth.com/resource-center/hl7-resources/hl7-data-types#sthash.BFf38jpz.dpuf

```

From the interface terminologies for the various sources we utilise as OCL, datatypes remain at a higher less granular level  eg Numeric , Coded etc. The reference terminologies like LOINC, ICD and SNOMED have no specified data types, and will mainly extend the Hl7 datatypes during an implementation. LOINC allows mapping the result of to a datatype of numeric, alpha or alphanumeric.  This API exposes a representation of datatypes as a top level resource. Datatypes are normalized across sources.
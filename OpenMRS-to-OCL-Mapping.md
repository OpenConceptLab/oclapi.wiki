This page illustrates how all fields in the OpenMRS v1.9 Concept Data Model map to OCL fields. This model is used during the import of the CIEL dictionary into OCL. It can also be used as a guide for OpenMRS implementers that are connecting to the OCL API.

## OpenMRS v1.9 Concept Data Model

[OpenMRS Wiki on the Concept Data Model](https://wiki.openmrs.org/display/docs/Concept+Data+Model)

![OpenMRS Concept Data Model](https://wiki.openmrs.org/download/attachments/36671129/openmrs_data_model_1.9.0-concepts.png?version=1&modificationDate=1349587444000&api=v2)

## OCL to OpenMRS Maps

| OCL Field | OpenMRS Field | Notes |
|----|----|----|----|----|
| mapping.external_id | concept_reference_term.uuid | Probably switching to concept_reference_map.uuid |



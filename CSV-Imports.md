### Overview
OCL provides APIs for importing CSV files and converting CSV files to JSON. CSV files submitted to the API must be compatible with the standard CSV template, which is designed to support the most common import scenarios. For scenarios not supported by the standard CSV template, you may work directly with (ocldev.oclcsvtojsonconverter)[https://github.com/OpenConceptLab/ocldev/blob/master/ocldev/oclcsvtojsonconverter.py#L20] or compose import scripts in JSON, which support all OCL features.

Multiple resource types, owners, and repositories can be mixed in a single CSV file. Columns are designed to reuse the same columns across resource types where possible. Columns that are not applicable to a particular resource type are ignored. Optional columns are omitted if blank.

### Examples:
* [Example CSV Import file](https://docs.google.com/spreadsheets/d/1PhHf_meN7EAa4aj3q_SkmFZThewD5mDeWhjoeHVbNio/edit?usp=sharing)

### CSV Columns
#### Organization
* resource_type - Organization
* id - 
* name - 
* company (Optional)
* website (Optional)
* location (Optional)
* public_access (Optional) - default="View"
* attr:* (Optional) - custom attributes
* attr_value[*], attr_key[*] - custom attributes

#### Repositories (Sources and Collections)
* resource_type - "Source" or "Collection"
* owner_id - OCL resource identifier of the OCL user or organization that will own this object
* owner_type (Optional) - "Organization" or "User"; default="Organization"
* id - OCL resource identifier
* name - 
* description (Optional) - 
* external_id (Optional) - 
* short_code (Optional) - Automatically set to `id` if omitted
* full_name (Optional) - Automatically set to `name` if omitted
* source_type (Optional) -
* public_access (Optional) - default="View"
* default_locale (Optional) - default="en"
* supported_locales (Optional) - default="en"
* website (Optional)
* custom_validation_schema (Optional)
* attr:* (Optional) - custom attributes
* attr_value[*], attr_key[*] - custom attributes

#### Concepts
* resource_type - "Concept"
* owner_id - OCL resource identifier of the OCL user or organization that will own this object
* owner_type (Optional) - "Organization" or "User"; default="Organization"
* source - OCL resource identifier of the source in which this concept will be defined
* id - OCL resource identifier
* retired (Optional) - default=False
* external_id (Optional) - 
* concept_class - 
* datatype (Optional) - default="None"
* Initial name:
  * name - 
  * name_locale (Optional) - default="en"
  * name_locale_preferred (Optional) - default=False
  * name_type (Optional) - 
  * name_external_id (Optional) - 
* Additional names:
  * name[**] - 
  * name_locale[**] (Optional) - default="en"
  * name_locale_preferred[**] (Optional) - default=False
  * name_type[**] (Optional) - 
  * name_external_id[**] (Optional) - 
* Initial Description:
  * description - 
  * description_locale (Optional) - default="en"
  * description_locale_preferred (Optional) - default=False
  * description_type (Optional) - 
  * description_external_id (Optional) - 
* **Additional Descriptions:**
  * description[**] - 
  * description_locale[**] (Optional) - default="en"
  * description_locale_preferred[**] (Optional) - default=False
  * description_type[**] (Optional) - 
  * description_external_id[**] (Optional) - 
* attr:* (Optional) - custom attributes
* attr_value[*], attr_key[*] - custom attributes
* **Concept Mappings:** (Where the concept defined in the row is the `from_concept`)
  * map_owner_id (Optional) - Automatically set to the concept `owner_id` if omitted
  * map_owner_type (Optional) - Automatically set to the concept `owner_type` if omitted
  * map_source (Optional) - Automatically set to the concept `source` if omitted
  * map_type[**] (Optional) - default="Same As"
  * to_concept must provide a minimum set of fields to resolve to a to_concept_url
    * map_to_concept_url[**] (Optional)
    * map_to_concept_id[**] (Optional)
    * map_to_concept_name[**] (Optional)
    * map_to_concept_owner_id[**] (Optional)
    * map_to_concept_owner_type[**] (Optional) - default="Organization"
    * map_to_concept_source[**] (Optional)

#### Standalone Internal Mappings
* resource_type - "Mapping"
* owner_id - OCL resource identifier of the OCL user or organization that will own this object
* owner_type (Optional) - "Organization" or "User"; default="Organization"
* source - OCL resource identifier of the source in which this concept will be defined
* map_type[**] (Optional) - default="Same As"
* from_concept must provide a minimum set of fields to resolve to a from_concept_url
  * map_from_concept_url[**] (Optional)
  * map_from_concept_id[**] (Optional)
  * map_from_concept_owner_id[**] (Optional)
  * map_from_concept_owner_type[**] (Optional) - default="Organization"
  * map_from_concept_source[**] (Optional)
* to_concept must provide a minimum set of fields to resolve to a to_concept_url
  * map_to_concept_url[**] (Optional)
  * map_to_concept_id[**] (Optional)
  * map_to_concept_name[**] (Optional)
  * map_to_concept_owner_id[**] (Optional)
  * map_to_concept_owner_type[**] (Optional) - default="Organization"
  * map_to_concept_source[**] (Optional)

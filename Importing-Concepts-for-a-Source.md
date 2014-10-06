##### Background
The set of concepts for a given source may number in the thousands, or tens of thousands, so there needs to be a process for populating these in bulk, and for applying updates over time.  This process currently exists in the form of a Django management command:

`Usage: ./manage.py import_concepts_to_source [options] [source_id] [concepts input file]`

##### Options
There is currently only one supported option: `--create-source-version`.  If specified, the script will create a new version of the specified source.  Existing concepts that are still active will be promoted to the new source version, and any new concept versions will originate in the new source version.

This is in contrast to the default behavior, which is to create new concept versions (if necessary) in the current latest version of the source.

##### Source ID
The value expected here is a Mongo object ID; not a mnemonic.  In the future, we may wish to accept the mnemonic instead of - or alternately with - the object ID.

##### Input File
The input file should be a valid [JSON Lines](http://jsonlines.org/) file.  Each line should be a valid JSON representation of the input expected by:

`POST [owner type]/[owner ID]/sources/[source ID]/concepts`

The spec is copied here for convenience:

##### Conditions that trigger a new concept version
* A concept is imported that did not exist in the previous source version.
* A previously existing concept is deactivated in the new source version.
* The imported version of a concept does not match the concept in the latest version of the source.

In order to be considered a "match", all of these fields must be identical:
* public_access
* concept_class
* datatype
* names
* descriptions
* extras

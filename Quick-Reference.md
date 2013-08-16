> **Quick Reference** is the _under development_ version of the API specification that uses a GitHub style modeling in which all sources and collections are owned by users and organizations. 
> Note that resource-specific pages in the documentation are associated with v0.1 of the specification. v0.3 documentation is all in this page at this time. Refer to [[Quick Reference v0.2]] and [[Quick Reference v0.1]] for other versions of the API specification.
>
> Documentation will be structured like this:
> * API Overview
> * Quick Reference Guide - broken up into logical groups
> * One page per resource that includes:
>     * Each REST verb that can performed on it, with a complete list of parameters for each
>     * Each sub-resource on this
>     * All references to this resource from other resources
>

***

#### API Endpoint
Haven't decide which of these:
* http://www.openconceptlab.org/api/v1
* http://api.openconceptlab.org/v1

#### Resource Summary
User Resources | User-Generated Resources | Terminology Resources | Normalized Concept<br>Resources
--- | --- | --- | ---
User<br>Organization | Collection<br>Tag<br>Star<br>~~Comment~~ | Source<br>Concept<br>Mapping | Class<br>Datatype<br>Maptype

#### Users and Organizations
* `users` represent individual authentication accounts on OCL
* `organizations` contain one or more `users` as members
* While both `users` and `organizations` can _own_ `sources` and `collections`, only authenticated `users` may edit or create content. `organizations` cannot edit any content (e.g. `concepts`, `mappings`, etc.) directly since they are unable to login to OCL; instead, authenticated users with appropriate privileges may edit content on behalf of the `organization` that owns it.
```
# users
GET /users                    # List users
GET /users/:user              # Get specific user
GET /users/:user/orgs         # List the specified users organizations

# orgs
GET /orgs                     # List organizations
GET /orgs/:org                # Get specific organization
GET /orgs/:org/members        # List members of an organization
```

#### Sources and Collections

* `sources` are versioned repositories of concepts (e.g. LOINC v1) - these are the only means of creating new concepts
* `collections` are versioned containers of concepts contained in one or more sources - these are how users organize concepts into useful lists
* `sources` and `collections` are accessed through the users or organizations that own them
```
# sources
/users/:user/sources                    # List sources for the user
/users/:user/sources/:source            # Get specific source for the user
/orgs/:org/sources                      # List sources for the organization
/orgs/:org/sources/:source              # Get specific source for the organization

# collections
/users/:user/collections                # List collections for the user
/users/:user/collections/:collection    # Get specific collection for the user
/orgs/:org/collections                  # List collections for the organization
/orgs/:org/collections/:collection      # Get specific collection for the organization
```

#### List Sources and Collections Across User and Organizations
* The `/sources` and `/collections` endpoints can be used to list or search sources and collections across all users and organizations
```
GET /sources               # List sources across all users and organizations
GET /sources?q=icd         # Search sources across all users and organizations
GET /collections           # List collections across all users and organizations
GET /collections?q=icd     # Search collections across all users and organizations
```

#### Versioning of Sources and Collections
* Major new releases (esp. non-backwards compatible releases) are considered a new source or collection, with the relationship between the 2 resources should be indicated in the metadata.
* Minor releases must be backwards compatible and are 
* The latest versions of sources and collections are accessed using the "magic" `latest` version number
* Specific versions of sources and collections are accessed using the version number (e.g. 1.01)
```
# sources
/users/:user/sources/:source/latest
/users/:user/sources/:source/:version
/orgs/:org/sources/:source/latest
/orgs/:org/sources/:source/:version

# collections
/users/:user/collections/:collection/latest
/users/:user/collections/:collection/:version
/orgs/:org/collections/:collection/latest
/orgs/:org/collections/:collection/:version
```

* An alternative model would organize major version releases with the same resource
```
# only writing out for sources
/users/:user/sources/:source/:majorVersion/latest
/users/:user/sources/:source/:majorVersion/:minorVersion
/orgs/:org/sources/:source/:majorVersion/latest
/orgs/:org/sources/:source/:majorVersion/:minorVersion

# examples:
/orgs/WHO/sources/ICD/10/latest
/orgs/Regenstrief/sources/LOINC/2/latest
/orgs/Regenstrief/sources/LOINC/2/44
```
* Use the `versions` sub-resource to view the available versions of a source or collection
```
/users/:user/sources/:source/versions
/orgs/:org/sources/:source/versions
/users/:user/collections/:collection/versions
/orgs/:org/collections/:collection/versions
```

#### Concepts via Sources
* `concepts` are owned by `sources` and are referenced by several other resources (e.g. `collections` and `mappings`)
* To retrieve the details of a concept, it must be accessed through the user or organization that owns it
```
# List concepts
/users/:user/sources/:source/latest/concepts
/users/:user/sources/:source/:version/concepts
/orgs/:org/sources/:source/latest/concepts
/orgs/:org/sources/:source/:version/concepts

# Search
/users/:user/sources/:source/latest/concepts?q=malaria
/orgs/:org/sources/:source/latest/concepts?q=malaria

# Get specific concept
/users/:user/sources/:source/latest/concepts/:conceptId
/orgs/:org/sources/:source/latest/concepts/:conceptId
```
* Several possible filters
```
# Filter
/users/:user/sources/:source/latest/concepts?class=:class&includeRetired=1
/orgs/:org/sources/:source/latest/concepts?dataytpe=:datatype
```
* One of these alternative methods might be more readable by making parts of the URL implicit - this should be determined only after we decide on how other fields and sub-resources within a source are accessed
```
GET /orgs/WHO/sources/ICD-10-WHO/A10.3
GET /orgs/WHO/sources/ICD-10-WHO/concepts/A10.3
GET /orgs/WHO/sources/ICD-10-WHO/latest/concepts/A10.3
```

#### Accessing Concepts via Collections
```
# collections
/users/[username]/collections/[collection-name]/versions/[major-version-number]/concepts
/orgs/[orgname]/collections/[collection-name]/versions/[major-version-number]/concepts
```

#### List Concepts Across Sources
* The `/concepts` endpoint can be used to list or search concepts across all sources
```
GET /concepts                      # List sources across all users and organizations
GET /concepts?q=malaria            # Search sources across all users and organizations
GET /concepts?class=:class         # List concepts by class
GET /concepts?datatype=:datatype   # List concepts by datatype
```

#### Normalized Resources
* `classes`, `datatypes`, and `maptypes` are normalized across `sources`

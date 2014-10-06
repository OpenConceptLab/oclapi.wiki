## Table of Contents
**Overview**
* [Overview](atom-feeds#overview)

**Feeds**
* [Concept Feed](atom-feeds#concept-feed)
* [Source Feed](atom-feeds#source-feed)
* [Collection Feed](atom-feeds#collection-feed)

## Overview
The OCL API exposes atom feeds at the level of concepts, sources, and collections. Atom feeds include only changes to the concepts, not changes to the metadata of the source or collection. For example, an update to the `source_type` of a source would not be reflected in the atom feed.

Examples:
`
GET /orgs/WHO/sources/ICD-10/concepts/A15.1/atom/
GET /orgs/WHO/sources/ICD-10/atom/
GET /orgs/OmniSDO/collections/StarterSet/concepts/atom/
`

## Concept Feed
* Get the atom feed of changes to a specific concept

`
/orgs/[:org]/sources/[:source]/concepts/[:concept]/atom/
/users/[:user]/sources/[:source]/concepts/[:concept]/atom/
/user/sources/[:source]/concepts/[:concept]/atom/
`

## Source Feed
* Get the atom feed of changes to concepts within a source

`
/orgs/[:org]/sources/[:source]/atom/
/users/[:user]/sources/[:source]/atom/
/user/sources/[:source]/atom/
`

## Collection Feed
* Get the atom feed of changes to concepts within a source

`
/orgs/[:org]/collections/[:collection]/concepts/atom/
/users/[:user]/collections/[:collection]/concepts/atom/
/user/collections/[:collection]/concepts/atom/
`


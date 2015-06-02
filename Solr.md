## Overview
OCL uses Solr in the background to support indexing and searching of all resources.

## Solr Configuration
* Solr is a java application. We run Solr with the included `Jetty` java container. The Jetty configuration is set by the file `/etc/default/jetty` , setting JETTY_HOME to `/opt/solr/` which is where we install solr.

## Maintaining Solr
* Rebuilding the index: `./manage.py rebuild_index`
* Rebuilding the index for a single organization, source, etc.:

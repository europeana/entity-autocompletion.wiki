If  we need to rebuild the index:
* erase all in europeana/data/index and rerun indexer
* new docs must comply to the schema.xml [array of docs]
* ./scripts/index-solr-documents

In order to recreate/update an index we must:
* drop current index:
    1. cd europeana-entity-completion/solr/europeana/data
    2. rm -rf index
    3. Stop server solr (in screen) then RESTART: scripts/start-solr-server.sh






sorlconfig.xml
schema.xml


In this section we develop 2 scenarios:

- changing SCHEMA (for index and retrieval)
- changing handlers 
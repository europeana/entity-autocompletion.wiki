If  we need to rebuild the index:
* erase all in europeana/data/index and rerun indexer
* new docs must comply to the schema.xml [array of docs]
* ./scripts/index-solr-documents

In order to recreate/update an index we must:
* drop current index:
    1. cd europeana-entity-completion/solr/europeana/data
    2. rm -rf index
    3. Stop server solr (in screen) then RESTART: scripts/start-solr-server.sh
* re-index new file:
    1. run: `curl localhost:8080/update -H Content-type:text/json --data-binary @../data/input_agents.json`
    2. run: `curl "localhost:8080/update?stream.body=<commit/>"`

It is also possible to "append" to the index, so for example without removing existent data we can also add concepts or places, running the 2 commands above (curl).

***

## Change schema (add new field to index)
schema.xml

## Change config (request handlers for different languages)
sorlconfig.xml




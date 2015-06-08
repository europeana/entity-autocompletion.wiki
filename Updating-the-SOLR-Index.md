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

The files currently loaded in the index are: [agents](https://github.com/europeana/entity-autocompletion/blob/master/src/test/resources/agents-with-lang-and-wiki-and-europeana-and-enrichment-08-06-2015.json) and [concepts](https://github.com/europeana/entity-autocompletion/blob/master/src/test/resources/concepts-and-clicks-08-06-2015.json).

***

## Change schema (add new field to index)
The file to be changed is schema.xml.

For example we recently wanted to add a new field named **enrichment** in the to be used in the ranking of entities retrieved.

The following line was inserted in the **\<fields\>** section of the schema.xml.

` <field name="enrichment" type="int" indexed="true" stored="true" />`

## Change config (request handlers for different languages)
sorlconfig.xml



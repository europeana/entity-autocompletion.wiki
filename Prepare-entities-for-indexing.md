For each entity we extract multiple names from many languages, provided by the Enrichment Framework, and add the desired fields along with the names (wikipedia_click, europeana_df, enrichments).

## In order to be able to add the fields to the file that needs to be indexed, we must first be able to extract them. In the following we explain: 1) how to extract the field values we are interested in (e.g. europeana_df) and 2) how to prepater the entities file for indexing.

## Extracting the values for europeana_df and wikipedia_click

### How to obtain europeana_df (Europeana document frequency):
- We need to retrieve correct entities from Europeana with their frequency. In order to do that we query Europeana with or queries built from “label” and “text” fields. Some preprocessing can also be done, we can eliminare single word labels/text and label/text containing one letter only from the OR queries. e.g. `who:"Raffaello Sanzio" OR who:"Raphael peintre"`
- Input: the file from Cesare, containing fields like: text or [lang]_labels
- Output: file with the Entity name and Europeana document frequency, namely the number of results retrieved from Europeana
- Run: ./scripts/get-entity-document-frequency.py 

### How to obtain wiki_clicks

## Create entities file for indexing  

In order to obtain the file to be indexed we need to process the file extracted from the _Harvest and mapping software (Cesare C.)_ and add the fields that we are interested in, following the next steps:

1. Extract entity
`./scripts/dump-surface-forms.py data/input.json data/agents-entities.json data/people.json agent`
2. Extract language surface form
`./scripts/export-language-surface-forms.py data/agents-entities.json data/20150406.json.gz data/agents-entities-with-lang.json`
3. Add Wikipedia clicks
`./scripts/add-wikipedia-click-frequency-to-solr-documents.py data/wikipedia-click-frequencies.tsv.gz data/agents-entities-with-lang.json data/agents-entities-with-lang-and-wiki.json`
4. Add Europeana doc freq
`./scripts/add-europeana-document-frequency-to-solr-documents.py ../europeana-tasks/europeana-df-sorted.tsv data/agents-entities-with-lang-and-wiki.json data/agents-entities-with-lang-and-wiki-and-europeana.json`
**NB!** to obtain europeana-df-sorted.tsv, please follow the procedure in the next section.

5. Add Europeana enrichments
`./scripts/add-agents-enrichments.py data/agents_enrichments.csv data/agents-entities-with-lang-and-wiki-and-europeana.json data/agents-entities-with-lang-and-wiki-and-europeana-and-enrichments.json`

For each entity we obtain a resulting json record:

`"{"de_labels": ["Charles Baudelaire"], "freebase_same_as": 0, "it_labels": ["Charles Baudelaire"], "same_as_n": 80, "text": ["Charles Baudelaire", "Baudelaire, Charles"], "enrichment": 82, "uri": "http://dbpedia.org/resource/Charles_Baudelaire", "en_title": "Charles Baudelaire", "fr_labels": ["Charles-Pierre Baudelaire", "Charles Baudelaire", "Baudelaire, Charles"], "fr_title": "Charles Baudelaire", "de_title": "Charles Baudelaire", "it_title": "Charles Baudelaire", "wikipedia_clicks": 23174, "type": "agent", "europeana_df": 196}"`


***

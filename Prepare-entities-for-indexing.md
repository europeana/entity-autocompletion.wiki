For each entity we extract multiple names from many languages, provided by the Enrichment Framework, and add the desired fields along with the names (wikipedia_click, europeana_df, enrichments).

In order to be able to add the fields to the file that needs to be indexed, we must first be able to extract them. In the following we explain: 1) how to extract the field values we are interested in (e.g. europeana_df) and 2) how to prepare the entities file for indexing.

***

### 1) Extracting the field values 

#### How to obtain europeana_df (Europeana document frequency):
- We need to retrieve correct entities from Europeana with their frequency. In order to do that we query Europeana with or queries built from “label” and “text” fields. Some preprocessing can also be done, we can eliminare single word labels/text and label/text containing one letter only from the OR queries. e.g. `who:"Raffaello Sanzio" OR who:"Raphael peintre"`
- Input: the file from Cesare, containing fields like: text or [lang]_labels
- Output: file with the Entity name and Europeana document frequency, namely the number of results retrieved from Europeana
- Run: ./scripts/get-entity-document-frequency.py 

The resulting file is available in `./src/test/resources/`: [europeana-df-sorted.tsv](https://github.com/europeana/entity-autocompletion/blob/master/src/test/resources/europeana-df-for-agents-24-04-sorted.tsv)

#### How to obtain wikipedia_clicks and enrichments

Both file were pre-produced. They are available in `./src/test/resources/`: [wikipedia-click-frequencies.tsv.gz](https://github.com/europeana/entity-autocompletion/blob/master/src/test/resources/wikipedia-click-frequencies.tsv.gz) and 
[agents_enrichments.csv](https://github.com/europeana/entity-autocompletion/blob/master/src/test/resources/agents_enrichments.csv).

***

### 2) Create entities file for indexing  

In order to obtain the file to be indexed we need to process the file extracted from the _Harvest and mapping software (Cesare C.)_ and add the fields that we are interested in, following the next steps:

1. Extract entity
`./scripts/dump-surface-forms.py data/input.json ./src/test/resources/agents-entities.json ./src/test/resources/people.json agent`
2. Extract language surface form
`./scripts/export-language-surface-forms.py ./src/test/resources/agents-entities.json ./src/test/resources/20150406.json.gz ./src/test/resources/agents-entities-with-lang.json`
3. Add Wikipedia clicks
`./scripts/add-wikipedia-click-frequency-to-solr-documents.py ./src/test/resources/wikipedia-click-frequencies.tsv.gz ./src/test/resources/agents-entities-with-lang.json ./src/test/resources/agents-entities-with-lang-and-wiki.json`
4. Add Europeana doc freq
`./scripts/add-europeana-document-frequency-to-solr-documents.py ./src/test/resources/europeana-df-sorted.tsv ./src/test/resources/agents-entities-with-lang-and-wiki.json ./src/test/resources/agents-entities-with-lang-and-wiki-and-europeana.json`   
**NB!** europeana-df-sorted.tsv file was produced after following the steps in Section 1.
5. Add Europeana enrichments
`./scripts/add-agents-enrichments.py ./src/test/resources/agents_enrichments.csv ./src/test/resources/agents-entities-with-lang-and-wiki-and-europeana.json ./src/test/resources/agents-entities-with-lang-and-wiki-and-europeana-and-enrichments.json`

**!** Note that the same process can be used also for generating **Concepts** or other types of entities. For the Concept entities we have a script `./scripts/add-concept-enrichments.py` which add the enrichment field with value **1** for each concept, since we currently have no values for concept enrichment and 1 is neutral for the boosted product.

***

For each entity we obtain a resulting json record:

`"{"de_labels": ["Charles Baudelaire"], "freebase_same_as": 0, "it_labels": ["Charles Baudelaire"], "same_as_n": 80, "text": ["Charles Baudelaire", "Baudelaire, Charles"], "enrichment": 82, "uri": "http://dbpedia.org/resource/Charles_Baudelaire", "en_title": "Charles Baudelaire", "fr_labels": ["Charles-Pierre Baudelaire", "Charles Baudelaire", "Baudelaire, Charles"], "fr_title": "Charles Baudelaire", "de_title": "Charles Baudelaire", "it_title": "Charles Baudelaire", "wikipedia_clicks": 23174, "type": "agent", "europeana_df": 196}"`
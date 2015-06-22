The ranking of the entity suggestions works in the following way:
* Each entity is represented as a document with several fields: pref names in several languages, alt labels in several languages, type, etc.
* the documents representing the entities are indexed in a solr core
* for each language the solr core has a copyfield containing all the pref-label/alt-labels for a language, English labels are injected in all the copyfields.
* the language copyfields are then indexed in two other fields: `[language]_text_suggest_ngram` (for English we simply have `text_suggest_ngram` ) and `[language]_text_suggest_edge` (for English we simply have `text_suggest_edge`)
    * the fields _**text_suggest_edge**_, have type 'text_suggest_edge' (see the Solr schema.xml). They contain, for each term, all the ngrams with length between 1 and 30 (e.g., picasso -> p, pi,ic, pic,ica, pica, picas ...). Given a query, it returns only the documents that match the beginning of the query,(so p.picasso won’t match picasso).
    * fields in _**text_suggest_ngram**_,  have type 'text_suggest_ngram' (see the solr schema.xml), they contain, for each term, all the ngrams with length between 1 and 20 (e.g., picasso -> p, pi,ic,ica, pic, pica, picas ...). given a query then it returns only the documents that have a ngram matching the query ( picasso will match p.picasso).
* given a query then the matching entities are retrieved and ranked using 
   	 `<str name="qf">[lang]_text_suggest^30 [lang]_text_suggest_ngram^50.0 </str>`
the entities are ranked boosting more if the query matches an ngram of the query, then the resulting score is multiplied for the boost score;

We tried different boosting scores, using the following features:
* `[enrichment]` The number of enrichments extracted from Europeana (provided by Hugo)
* `[wikipedia_clicks]`  Wikipedia Clicks, wikipedia recently released a dataset containing the number of views for each article, we use this number as a signal of global relevance for an entity.
* `[europeana_df]` Europeana Document Frequency, the number of documents related to the entity in Europeana. We use this feature for evaluating the local relevance of an entity.

The SORL ranking function allow multiple parameters (more on this here: https://cwiki.apache.org/confluence/display/solr/Function+Queries)

The current ranking function we use for the demo is:

    <requestHandler name="/suggest" class="solr.SearchHandler">
    <lst name="defaults">
    <str name="echoParams">explicit</str>
    <str name="defType">edismax</str>
    <str name="rows">10</str>
    <str name="fq">europeana_df:[1 TO *]</str>
    <str name="qf">text_suggest^30 text_suggest_ngram^50.0</str>
    <str name="pf">text_suggest_edge^50.0</str>
    <str name="bf">product(europeana_df,wikipedia_clicks,enrichment)</str>
    </lst>
    </requestHandler> 

>**!** It is important to note that for certain entities we do not have values regarding wikipedia_clicks or >enrichment, thus the implicit value is **-1**. This value can influence the ranking as it can yield negative >scores. This aspect is not solved yet and needs further understanding before putting it in production. (For >concepts, since enrichments are always missing the implicit value is 1 thus does not affect the product.)

The main fields involved in the calculation of the scores are:
* text_suggest
* text_suggest_ngram
* text_suggest_edge
* europeana_df
* wikipedia_clicks
* enrichment

The main elements of the ranking function are: 
* q - Defines the raw input strings for the query.
* qf - Query Fields: specifies the fields in the index on which to perform the query. If absent, defaults to df.
* pf - Phrase Fields: boosts the score of documents in cases where all of the terms in the q parameter appear in close proximity
* bf - Boost Functions: specifies functions to be applied to boosts.

For more details, the parameters of the ranking function are explained here: [The DisMax Query Parser](https://cwiki.apache.org/confluence/display/solr/The+DisMax+Query+Parser).

*** 

### Trying out different ranking functions and parameter weighing schemes

In [Ranking Evaluation Results](https://docs.google.com/spreadsheets/d/1fMiAbUVWOGq0l5Piqb-U8viySkiUNNGUu-Ey-KTgKAw/edit?usp=sharing) we can find several variations of the ranking function with evaluation results. For more details on the evaluation please visit [Evaluation of ranking functions](https://github.com/europeana/entity-autocompletion/wiki/Evaluation-of-ranking-functions)

After deciding what ranking function to use, we can change the ranking function found in `./solr/europeana/conf/solrconfig.xml` in the **/suggest solr.SearchHandler**. The changes to the ranking function can be made in this section.

After changing the ranking function, we need to re-compile and restart the SORL service (instruction available in [README.md](https://github.com/europeana/entity-autocompletion/blob/master/README.md)).
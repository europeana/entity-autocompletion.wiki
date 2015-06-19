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

The main fields are:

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

For more details, the parameters of the ranking function are explained here: [The DisMax Query Parser](https://cwiki.apache.org/confluence/display/solr/The+DisMax+Query+Parser)


In [Ranking Evaluation Results](https://docs.google.com/spreadsheets/d/1fMiAbUVWOGq0l5Piqb-U8viySkiUNNGUu-Ey-KTgKAw/edit?usp=sharing) we can find several variations of the ranking function with evaluation results. 

After deciding what ranking function to use, we can change the ranking function found in `./solr/europeana/conf/solrconfig.xml` in the **/suggest solr.SearchHandler**. The changes to the ranking function can be made in this section.

After changing the ranking function, we need to re-compile and restart the SORL service (instruction available in [README.md](https://github.com/europeana/entity-autocompletion/blob/master/README.md)).
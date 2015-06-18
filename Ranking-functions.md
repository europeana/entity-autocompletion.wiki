The ranking function


In [Ranking Evaluation Results](https://docs.google.com/spreadsheets/d/1fMiAbUVWOGq0l5Piqb-U8viySkiUNNGUu-Ey-KTgKAw/edit?usp=sharing) we can find several variations of the ranking function.

After deciding what ranking function to use, we can change the ranking function found in `./solr/europeana/conf/solrconfig.xml` in the **/suggest solr.SearchHandler**.

The current ranking function is:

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

The changes to the ranking function can be made in this section.

After changing the ranking function, we need to re-compile and restart the SORL service (instruction available in [README.md](https://github.com/europeana/entity-autocompletion/blob/master/README.md)).
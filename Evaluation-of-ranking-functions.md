In order to evaluate how successful the entity ranking function for the auto-completion, we have created a Logger which stores all activity on the demo. We sampled several frequent queries from Europeana logs which we have used as queries also for the Entity Autocompletion Demo. After this we were able to match queries to the adequate entities. After this we manually annotated the given queries (more appropriately beginnings of queries e.g. "moz" for Mozart) with the correctly matching entity, so as to create a benchmark dataset of pairs (user query, desired entity): [Query Entity pairs](https://docs.google.com/spreadsheets/d/1UW512LwW3u2K9pJIHLykZGl4FENfOA6PdvGj9OoF05Q/edit?usp=sharing).

Using this mapping we were able to test the average position of the correct entities in the suggestion list for the selected queries, with different types of ranking and boosting functions. We performed Grid Search for finding the best weights for the fields in the ranking function. Some of the achieved results are presented in: [Ranking Evaluation Results](https://docs.google.com/spreadsheets/d/1fMiAbUVWOGq0l5Piqb-U8viySkiUNNGUu-Ey-KTgKAw/edit?usp=sharing).

The evaluation code can be found in `./log-processing/eval-ranking.py` where we tested out the various ranking functions which can be seen in the document above. Some documentation is also available in the evaluation script. The code can be run on the query log file containing the clicks recorded for each query:

`python eval-ranking.py log-processing/lab-experiment-log-only-clicks.json` 

The result represents the average position of the correct entities in the retrieved list of suggestions.

### More on logging
More details about the logging [User Activity Log documentation](https://github.com/europeana/entity-autocompletion/wiki/User-log-for-the-Autocompletion-Demo).

### Changing the ranking function

After deciding what ranking function to use, we can change the ranking function found in `./solr/europeana/conf/solrconfig.xml` in the **/suggest solr.SearchHandler**. The changes to the ranking function can be made in this section.

After changing the ranking function, we need to re-compile and restart the SORL service (instruction available in [README.md](https://github.com/europeana/entity-autocompletion/blob/master/README.md)).
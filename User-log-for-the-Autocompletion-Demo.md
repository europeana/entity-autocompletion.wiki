The functionality of the Logging can be seen in [RestRequestLogger.java](https://github.com/europeana/entity-autocompletion/blob/master/src/main/java/eu/europeana/util/RestRequestLogger.java) and is invocated by the REST service ([JsonPService](https://github.com/europeana/entity-autocompletion/blob/master/src/main/java/eu/europeana/suggest/rest/JsonpService.java)) which records actions by calling the **log** method.
Everytime a user makes an action, that action is recorded in the log file, e.g. writes a letter or clicks on an entity.

The log file produced by the users' activity (daily files) while using the demo can be found in: `./rest-logs`. 
For evaluating the ranking, we use the query log to see the clicked entities corresponding to queries. 

For these purpose we created two scripts that help process the log file (in `./log-processing`):
*  `log-stats.py` takes as input a log file, parses the json and computes the average position of clicks
*  `eval-rankings.py` allows to evaluate multiple ranking function and get the average position of the correct results in the result rankings. Takes as input a filter file with the clicks (e.g. [lab-experiment-log-only-clicks.json](https://github.com/europeana/entity-autocompletion/blob/master/log-processing/lab-experiment-log-only-clicks.json)). The details for each function are described in this script and more information on ranking function can be found in the SOLR documentation.
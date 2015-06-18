The functionality of the Logging can be seen in [RestRequestLogger.java](https://github.com/europeana/entity-autocompletion/blob/master/src/main/java/eu/europeana/util/RestRequestLogger.java) and is invocated by the REST service ([JsonPService](https://github.com/europeana/entity-autocompletion/blob/master/src/main/java/eu/europeana/suggest/rest/JsonpService.java)) which records actions by calling the **log** method.
Everytime a user makes an action, that action is recorded in the log file, e.g. writes a letter or clicks on an entity. Accordingly the log file contains to types of records: QUERY and CLICK. The query presents all the retrieved results while CLICK, besides showing the retrieved results, also indicates the entity clicked and in which position.

Summing up a log entry contains, in broad lines:
* the query
* the language
* the total number of results
* the list of suggestions (usually set by `"itemCount":10`)
* the selected entity*
* the time of the click*
* the IP of the user*
* the user agent*
* the click position*

\* These elements are present when an entity has been selected (clicked).

Example:

`{"type":"CLICK",`
  `"response":{"query":"ba","language":"de","totalResults":5390,"itemCount":10,`

`"suggestions":`

`[{"prefLabel":{"de":"Li Bai","it":"Li Bai","fr":"Li Bai","en":"Li Bai"}, "uri":"http://data.europeana.eu/agent/Li_Bai","image":"http://wikiname2image.herokuapp.com/Li_Bai","type":"agent","search":"entity:http://data.europeana.eu/agent/Li_Bai","europeana_df":16,"wikipedia_clicks":7389},`

`{"prefLabel":{"de":"Johann Sebastian Bach","it":"Johann Sebastian Bach","fr":"Johann Sebastian Bach","en":"Johann Sebastian Bach"},"uri":"http://data.europeana.eu/agent/Johann_Sebastian_Bach", "image":"http://wikiname2image.herokuapp.com/Johann_Sebastian_Bach","type":"agent","search":"entity:http://data.europeana.eu/agent/Johann_Sebastian_Bach","europeana_df":4271,"wikipedia_clicks":73824},`

`...`

`"selected":{"prefLabel":{"de":"Johann Sebastian Bach","it":"Johann Sebastian Bach","fr":"Johann Sebastian Bach","en":"Johann Sebastian Bach"},"uri":"http://data.europeana.eu/agent/Johann_Sebastian_Bach", "image":"http://wikiname2image.herokuapp.com/Johann_Sebastian_Bach","type":"agent","search":"entity:http://data.europeana.eu/agent/Johann_Sebastian_Bach","europeana_df":4271,"wikipedia_clicks":73824},`

`"time":1426099371976,"timeStr":"Mar 11, 2015 7:42:51 PM","ip":"146.48.82.89","userAgent":"Mozilla/5.0 (Macintosh; Intel Mac OS X 10.8; rv:36.0) Gecko/20100101 Firefox/36.0","clickPos":1}`

**!** Note that click position starts from 0, so `"clickPos":1` means the second entity has been selected.

The log file produced by the users' activity (daily files) while using the demo can be found in: `./rest-logs`. 
For evaluating the ranking, we use the query log to see the clicked entities corresponding to queries. 

For these purpose we created two scripts that help process the log file (in `./log-processing`):
*  `log-stats.py` takes as input a log file, parses the json and computes the average position of clicks
*  `eval-rankings.py` allows to evaluate multiple ranking function and get the average position of the correct results in the result rankings. Takes as input a filter file with the clicks (e.g. [lab-experiment-log-only-clicks.json](https://github.com/europeana/entity-autocompletion/blob/master/log-processing/lab-experiment-log-only-clicks.json)). The details for each function are described in this script and more information on ranking function can be found in the SOLR documentation.
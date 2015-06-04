For each entity we extract multiple names from many languages available in Wikidata.

For each entity we have a json record. e.g. "PUT example here"

How do we obtain each feature:
* Europeana DF (document frequency):
    - We need to retrieve correct entities from Europeana with their frequency. In order to do that we query Europeana with or queries built from “label” and “text” fields. Some preprocessing can also be done, we can eliminare single word labels/text and label/text containing one letter only from the OR queries. e.g. `who:"Raffaello Sanzio" OR who:"Raphael peintre"`
    - Input: the file from Cesare, containing fields like: text or [lang]_labels
    - Output: file with the Entity name and Europeana document frequency, namely the number of results retrieved from Europeana
    - Run: ./scripts/get-entity-document-frequency.py 

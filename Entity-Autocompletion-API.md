# Europeana Entity Autocompletion API

The Europeana Entity Autocompletion API allows users to perform queries using standard keywords, entities, or both. The API suggests a list of entities that could be represented by the user query. e.g.,  for the query leonard, it would suggest the entities “Leonardo da Vinci” “Leo Tolstoy” or “Leonard Cohen”.  

While the user types a query, the list of entities evolves to present just the entities that could be represented by the current substring. As an example, if the user types “Pi”, entities like “Pisa” and “Picasso” could be suggested, but then if he adds a c, i.e., “Pic”, Pisa would be removed from the list of the candidates. 

![Autocompletion example](https://www.dropbox.com/s/6bbvzy33b6z8rgr/EuropeanaDemo.png?dl=0)

It is also important to support:
* Multiple ways to mention the same entity: Picasso could be referred as picasso, pablo ruiz picasso or pablo ruiz y picasso, it is important to catch all the different ways to mention an entity; 
* Multiple languages: the API should support multiple languages: this means supporting mentions of an entity in different languages, as well as exposing the entity metadata in the required language (for example, Leonardo Da Vinci in French is Léonard de Vinci. 

At the moment the Entity Collection contains the English surface forms, so the service works only for the English language. Other surface forms have been added to the index: Italian, French, German, so language specific auto-completion could be implemented. Moreover, the Entity Collections contains only entities of type AGENT and CONCEPT, so the service will only complete queries about agents.

### Keywords and Entities
The user should be able to query mixing entities and simple keywords. This would be supported by the html interface and the javascript client. If the user selects one of the suggested entities, the system must show the selected entity in the query textbox, otherwise if the user avoid to select an entity for the substring the interface must present a keyword.

Everytime the user presses enter or selects a suggested entity, a search is performed. The user can build a complex query combining entity queries with keyword queries. (The interface not only suggests entities, but also will auto 'complete' the suggestions. The UI allows the user to either click on an entity from the suggestions, or press enter indicating he agrees with the autocompletion. For both actions, a search should be performed).

For example the system should allow to compose the query “Leonardo Da Vinci life”, where Leonardo is an entity and “life” is a keyword. 

**Please Note**: the javascript logic queries the rest service every time the user press a key (the request rate will have to be configurable, otherwise it could overaload the api, in the prototype we used the Twitter’s library Typeahead which allows to set up the client caching and the maximum rate).

### Software

The Solr Server is queried by the rest service that implements the REST API described before. We have built a prototype which consists of a back end in Solr+Java, that exposes a REST service using JAX-RS. The GUI is built using the jQuery framework and the Twitter’s API called Typeahead, to implement the entity suggestions. Suggestions for a query are ranked using the Solr NGram Feature.
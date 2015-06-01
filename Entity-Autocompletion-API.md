# Europeana Entity Autocompletion API

The Europeana Entity Autocompletion API will allow users to perform queries using standard keywords, entities, or both. The API suggests a list of entities that could be represented by the user query. e.g.,  for the query leonard, it would suggest the entities “Leonardo da Vinci” “Leo Tolstoy” or “Leonard Cohen”.  While the user types a query, the list of entities will evolve to present just the entities that could be represented by the current substring. 

As an example, if the user types “Pi”, entities like “Pisa” and “Picasso” could be suggested, but then if he adds a c, i.e., “Pic”, Pisa would be removed from the list of the candidates. 

It is also important to support:
* Multiple ways to mention the same entity: Picasso could be referred as picasso, pablo ruiz picasso or pablo ruiz y picasso, it is important to catch all the different ways to mention an entity; 
* Multiple languages: the API should support multiple languages: this means supporting mentions of an entity in different languages, as well as exposing the entity metadata in the required language (for example, Leonardo Da Vinci in French is Léonard de Vinci. 

### Keywords and Entities
The user should be able to query mixing entities and simple keywords. This would be supported by the html interface and the javascript client. If the user selects one of the suggested entities, the system must show the selected entity in the query textbox, otherwise if the user avoid to select an entity for the substring the interface must present a keyword.

Everytime the user presses enter or select a suggested entity a search is performed. The user can build a complex query combining entity queries with keyword queries. (The interface not only suggests entities, but also will auto 'completes' the suggestions. But then it's just a UI thing, either I click on an entity from the suggestions, or I press enter indicating I agree with the autocompletion. For both actions, a search should be performed).

Example the system should allow to compose the query Leonardo Da Vinci life, where leonardo is an entity while “life” is a keyword. 

**Please Note**: the javascript logic will have to query the rest service every time the user press a key (the request rate will have to be configurable, otherwise it could overaload the api, in the prototype we used the Twitter’s library Typeahead which allows to set up the client caching and the maximum rate)



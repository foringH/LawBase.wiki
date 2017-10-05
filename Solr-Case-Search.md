# CaseSearchRestController
The file is in 'com.solr.lawbase.search.cases' package.
## Public API
In case core-similar to collection in mongo database-you can search on the following fields only:
* id
* title
* author id 
* firstParty
* secondParty
* year
* courtBookTitle
* sources
* keywords
* subject
* summary
* transcript
### findByField
This method finds the cases that matches the word in a particular field of a case.
It takes 'field' & 'value' as parameter where 'field' indicates the field name you want to search the word in (e.g- title, summary, transcript) & 'value' is the word you want to search. If the parameter 'field' contains the value 'all', it searches in all the fields.
It returns a json object which contains the matching case list.
### findByAnyField
This method finds the cases that matches the word in any field of a case.
It takes only 'value' as a parameter where 'value' is the word you want to search.
It returns a json object which contains the matching case list.
### rebuildIndex
Call this method to create indexing of case for the solr search again.
It takes no argument & returns a string "indexing".
### statsIndex
Use this method to check the indexing status of the case core.
It takes no argument & returns a JSON object containing the status of the case core (e.g- time taken, total records). 


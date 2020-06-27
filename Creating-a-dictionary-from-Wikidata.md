
## what is wikidata?
Here's last year's tutorial:
https://github.com/petermr/tigr2ess/blob/master/wikimedia/wikidata.md

Make sure you understand `items` and `properties`

## wikidata links
A dictionary consists of terms (used for lexical matching). To make those understood to machines and humans we link them to Wikidata. 
In favourable cases you may find that all your terms are already in Wikidata and have  a common Wikidata Property. 
We'll take "funders" .

### Additions : Vaishali Arora

* Creating a dictionary using Wikidata Query Service/SPARQL saves time and energy. Wikidata is a knowledge database and SPARQL is a language to formulate queries using knowledge databases.
* To start with, open the home page of WDQS/SPARQL : https://www.wikidata.org/wiki/Wikidata:WikiFactMine/Core_SPARQL
* From the list on the left hand side of the home page, go to Query Service, this takes you to: https : //query.wikidata.org/
* This opens the SPARQL query page where you can add your query. If you find any trouble in creating a SPARQL Query, you can create it from: 
       https://www.wikidata.org/wiki/Wikidata:SPARQL_query_service/Query_Helper#How_to_create_a_Query?
     

    OR You can create a query without knowing SPARQL, it's too easy. Go to Query Helper on the left side of Query Editor and apply filters to 
     your search, then test it by running the query and so on.
* Wikidata Query Service provides various tools to build a SPARQL Query. One of them is Wikidata Query Builder : 
     
      https://tools.wmflabs.org/wd-query-builder/

* Just do the related search and Click on 'Show Query', this has built a SPARQL Query for you. eg. in my case, the property is Crossref Funder ID (P3153) and the value I chose is 'any' as each funder has a different value so in order to create a list of funders, I cannot choose a single value for the same.
* Set the limit of your results, it is by default 20, you can change it by clicking on to 'Query Options', I changed it to 20000 and got 13442 results.
* Go to 'Search results: You will get a list of the items which you are searching for.
* You can download the list by clicking on to 'Download', I downloaded it in .json format and converted it to .txt file.
* Used this file as the input file for creating the dictionary using amidict by following these steps:
    https://github.com/petermr/openVirus/blob/master/dictionaries/funders/funders_dictionary.md

* Reference TUTORIAL : https://www.youtube.com/watch?v=kJph4q0Im98





## Wikidata/SPARQL Query Service:

* Wikidata is a free and open knowledge base that can be read and edited by both humans and machines.
* Wikidata acts as central storage for the structured data of its Wikimedia sister projects including Wikipedia, Wikivoyage, Wiktionary, Wikisource, and others.

## Usage of Wikidata/SPARQL Query Service:

* Creating a dictionary using Wikidata Query Service/SPARQL saves time and energy. Wikidata is a knowledge database and SPARQL is a language to formulate queries using knowledge databases.
* To start with, open the home page of WDQS/SPARQL : https://www.wikidata.org/wiki/Wikidata:WikiFactMine/Core_SPARQL
* From the list on the left hand side of the home page, go to Query Service, this takes you to: https : //query.wikidata.org/
* This opens the SPARQL query page where you can add your query. If you find any trouble in creating a SPARQL Query, you can create it from: 
       https://www.wikidata.org/wiki/Wikidata:SPARQL_query_service/Query_Helper#How_to_create_a_Query?
     

    OR You can create a query without knowing SPARQL, it's too easy. Go to Query Helper on the left side of Query Editor and apply filters to 
     your search, then test it by running the query and so on.
* Wikidata Query Service provides various tools to build a SPARQL Query. One of them is Wikidata Query Builder : 
     
      https://wd-query-builder.toolforge.org/

* Just do the related search and Click on 'Show Query', this has built a SPARQL Query for you. eg. in my case, the property is Crossref Funder ID (P3153).
* Set the limit of your results, it is by default 20, you can change it by clicking on to 'Query Options', I changed it to 20000 and got 13442 results.
* Go to 'Search results': You will get a list of the items which you are searching for.
* Go to 'link' and then 'SPARQL endpoint' and it's done.
* The dictionary created is : https://github.com/petermr/openVirus/blob/master/dictionaries/funders/sparql%20(4)

* Reference TUTORIAL for creating queries : https://www.youtube.com/watch?v=kJph4q0Im98


## adding labels
We often need the human-readable labels for an Item. Almost all items have labels. However you have to use a `label SERVICE` for this:
```
SELECT ?funder ?funderLabel WHERE {
  ?funder wdt:P3153 ?crossrefid .
SERVICE wikibase:label { bd:serviceParam wikibase:language "[AUTO_LANGUAGE],en". }
}
```

Every item has a `label` defined by adding `Label` as a suffix. So `funder` has `funderLabel` . The label is not a property but has to be *generated*. This is through a `SERVICE`
```
SERVICE wikibase:label { bd:serviceParam wikibase:language "[AUTO_LANGUAGE],en". }
```
This is not easy to remember. It will generate labels for all the variables (i.e. `?foo`) in the SELECT.

Here's the first part of my output:
```
funder.         funderLabel
 wd:Q750619	Chugai Pharmaceutical Co.
 wd:Q746879	British Medical Research Council
 wd:Q782600	Linköping University
```

***

## SPARQL query for creating the `Country dictionary`

Maintained by: Ambreen H

* **Wikidata Query Service** was used to write a query for retrieving all ISO counties and their details: 
* Care is taken to remove flags from the list of synonyms. They appear there because they are two characters from  [RGI aplhabets](https://en.wikipedia.org/wiki/Regional_Indicator_Symbol)


* Code used with explanations in comments:

```
## Select Query was used to retrieve specific results (Country name, wiki data number, Synonyms)
SELECT ?wikidata ?wikidataLabel ?code ?wikipedia ?wikidataAltLabel ?alt (?wikidataLabel as ?term) { 

## Forcing particular query execution order
  hint:Query hint:optimizer "None" . 

## all ISO countries 
  ?wikidata wdt:P297 ?code.

## Optional details about the countries like links to wikipaedia pages for each country to be presented in a seperate column
  OPTIONAL { ?wikipedia schema:about ?wikidata; schema:isPartOf <https://en.wikipedia.org/> }
  SERVICE wikibase:label {
    bd:serviceParam wikibase:language "en".

## Selecting the prefered label 
    ?wikidata skos:altLabel ?wikidataAltLabel ; rdfs:label ?wikidataLabel         
  } 

## Making sure the RGI alphabets of the flags are not rendered as flags and they appear as simple alphabets by specifying the acceptable characters. 
  BIND (REPLACE(REPLACE(?wikidataAltLabel, "(, )?[🇦-🇿]{2}", ""), "^, ", "") AS ?alt )
}
```
QUERY: [SPARQL Query](https://query.wikidata.org/#%23%23%20Select%20Query%20was%20used%20to%20retrieve%20specific%20results%20%28Country%20name%2C%20wiki%20data%20number%2C%20Synonyms%29%0ASELECT%20%3Fwikidata%20%3FwikidataLabel%20%3Fcode%20%3Fwikipedia%20%3FwikidataAltLabel%20%3Falt%20%28%3FwikidataLabel%20as%20%3Fterm%29%20%7B%20%0A%0A%23%23%20Forcing%20particular%20query%20execution%20order%0A%20%20hint%3AQuery%20hint%3Aoptimizer%20%22None%22%20.%20%0A%0A%23%23%20all%20ISO%20countries%20%0A%20%20%3Fwikidata%20wdt%3AP297%20%3Fcode.%0A%0A%23%23%20Optional%20details%20about%20the%20countries%20like%20links%20to%20wikipaedia%20pages%20for%20each%20country%20to%20be%20presented%20in%20a%20seperate%20column%0A%20%20OPTIONAL%20%7B%20%3Fwikipedia%20schema%3Aabout%20%3Fwikidata%3B%20schema%3AisPartOf%20%3Chttps%3A%2F%2Fen.wikipedia.org%2F%3E%20%7D%0A%20%20SERVICE%20wikibase%3Alabel%20%7B%0A%20%20%20%20bd%3AserviceParam%20wikibase%3Alanguage%20%22en%22.%0A%0A%23%23%20Selecting%20the%20prefered%20label%20%0A%20%20%20%20%3Fwikidata%20skos%3AaltLabel%20%3FwikidataAltLabel%20%3B%20rdfs%3Alabel%20%3FwikidataLabel%20%20%20%20%20%20%20%20%20%0A%20%20%7D%20%0A%0A%23%23%20Making%20sure%20the%20RGI%20alphabets%20of%20the%20flags%20are%20not%20rendered%20as%20flags%20and%20they%20appear%20as%20simple%20alphabets%20by%20specifying%20the%20acceptable%20characters.%20%0A%20%20BIND%20%28REPLACE%28REPLACE%28%3FwikidataAltLabel%2C%20%22%28%2C%20%29%3F%5B%F0%9F%87%A6-%F0%9F%87%BF%5D%7B2%7D%22%2C%20%22%22%29%2C%20%22%5E%2C%20%22%2C%20%22%22%29%20AS%20%3Falt%20%29%0A%7D)

Results: [Country Dictionary SPARQL without flags](https://github.com/petermr/openVirus/blob/master/dictionaries/country/country_without_flags.xml)

(PMR comment; The "letters" in the replacement of the flags are NOT the normal characters A-Z. Do not try to type them. Also if you cut and paste make sure that your tools' charset uses "UTF-8" as otherwise they might be corrupted.


## SPARQL query for "Diseases name in Hindi"

By: Dheeraj kumar with the help of mentor "Lakshmi Devi Priya"

* This wiki data query has been created so that we can get the names of diseases in Hindi.

* It is to be noted here that the language should be "hi".

* The following is all the commands to get it.

 1.First write item itemAltLabel itemDescripation in "SELECT" ie select your query.

"SELECT ?item ?itemLabel ?itemAltLabel ?itemDescription"

 2.Now provide information about your item (where "P31" for "instance of" and "Q12136" for "diseases").

"WHERE {
  ?item wdt:P31 wd:Q12136."

 3.Now you select the language(Ex:- "en" for English and "hi" for Hindi).

"SERVICE wikibase:label { bd:serviceParam wikibase:language "hi". }
}".
And following is the link to sparql query.
(https://w.wiki/YbR).

* Full query as follows.

  "SELECT ?item ?itemLabel ?itemAltLabel ?itemDescription WHERE{
      ?item wdt:P31 wd:Q12136.
  SERVICE wikibase:label { bd:serviceParam wikibase:language "hi". } }"
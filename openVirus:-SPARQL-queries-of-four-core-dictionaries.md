# Restful URL of the dictionaries
- [Country](https://github.com/petermr/openVirus/wiki/openVirus:-SPARQL-queries-of-four-core-dictionaries#country-restful-url)
- [Disease](https://github.com/petermr/openVirus/wiki/openVirus:-SPARQL-queries-of-four-core-dictionaries#disease-restful-url)
- [Drug](https://github.com/petermr/openVirus/wiki/openVirus:-SPARQL-queries-of-four-core-dictionaries#drug-restful-url)
- [Organization](https://github.com/petermr/openVirus/wiki/openVirus:-SPARQL-queries-of-four-core-dictionaries#organization-restful-url) 
## Country
#### Created by Ambreen H.
SPARQL query:
```
## Select Query was used to retrieve specific results (Country name, wiki data number, Synonyms)
SELECT ?wikidata ?wikidataLabel (?code as ?_iso3166) ?wikipedia (?wikidataAltLabel as ?alt) ?synonym ?wikidataDescription  (?wikidataLabel as ?term) { 

## Forcing particular query execution order
  hint:Query hint:optimizer "None" . 

## all ISO countries 
  ?wikidata wdt:P297 ?code.

## Optional details about the countries like links to wikipaedia pages for each country to be presented in a seperate column
  OPTIONAL { ?wikipedia schema:about ?wikidata; schema:isPartOf <https://en.wikipedia.org/> }
  SERVICE wikibase:label {
    bd:serviceParam wikibase:language "en".

## Selecting the prefered label 
    ?wikidata skos:altLabel ?wikidataAltLabel ; rdfs:label ?wikidataLabel; schema:description  ?wikidataDescription          
  } 

## Making sure the RGI alphabets of the flags are not rendered as flags and they appear as simple alphabets by specifying the acceptable characters. 
  BIND (REPLACE(REPLACE(?wikidataAltLabel, "(, )?[🇦-🇿]{2}", ""), "^, ", "") AS ?synonym )
}

 ORDER BY (?wikidataLabel)
```
### Country: Restful URL
Click [here](https://query.wikidata.org/#%23%23%20Select%20Query%20was%20used%20to%20retrieve%20specific%20results%20%28Country%20name%2C%20wiki%20data%20number%2C%20Synonyms%29%0ASELECT%20%3Fwikidata%20%3FwikidataLabel%20%28%3Fcode%20as%20%3F_iso3166%29%20%3Fwikipedia%20%28%3FwikidataAltLabel%20as%20%3Falt%29%20%3Fsynonym%20%3FwikidataDescription%20%20%28%3FwikidataLabel%20as%20%3Fterm%29%20%7B%20%0A%0A%23%23%20Forcing%20particular%20query%20execution%20order%0A%20%20hint%3AQuery%20hint%3Aoptimizer%20%22None%22%20.%20%0A%0A%23%23%20all%20ISO%20countries%20%0A%20%20%3Fwikidata%20wdt%3AP297%20%3Fcode.%0A%0A%23%23%20Optional%20details%20about%20the%20countries%20like%20links%20to%20wikipaedia%20pages%20for%20each%20country%20to%20be%20presented%20in%20a%20seperate%20column%0A%20%20OPTIONAL%20%7B%20%3Fwikipedia%20schema%3Aabout%20%3Fwikidata%3B%20schema%3AisPartOf%20%3Chttps%3A%2F%2Fen.wikipedia.org%2F%3E%20%7D%0A%20%20SERVICE%20wikibase%3Alabel%20%7B%0A%20%20%20%20bd%3AserviceParam%20wikibase%3Alanguage%20%22en%22.%0A%0A%23%23%20Selecting%20the%20prefered%20label%20%0A%20%20%20%20%3Fwikidata%20skos%3AaltLabel%20%3FwikidataAltLabel%20%3B%20rdfs%3Alabel%20%3FwikidataLabel%3B%20schema%3Adescription%20%20%3FwikidataDescription%20%20%20%20%20%20%20%20%20%20%0A%20%20%7D%20%0A%0A%23%23%20Making%20sure%20the%20RGI%20alphabets%20of%20the%20flags%20are%20not%20rendered%20as%20flags%20and%20they%20appear%20as%20simple%20alphabets%20by%20specifying%20the%20acceptable%20characters.%20%0A%20%20BIND%20%28REPLACE%28REPLACE%28%3FwikidataAltLabel%2C%20%22%28%2C%20%29%3F%5B%F0%9F%87%A6-%F0%9F%87%BF%5D%7B2%7D%22%2C%20%22%22%29%2C%20%22%5E%2C%20%22%2C%20%22%22%29%20AS%20%3Fsynonym%20%29%0A%7D%0A%0A%20ORDER%20BY%20%28%3FwikidataLabel%29) to run this query on the Wikidata query service. 

## Disease
#### Created by Lakshmi Devi Priya, Dheeraj Kumar. 
SPARQL query:
```
SELECT DISTINCT ?wikidata ?wikidataLabel ?wikipedia ?wikidataAltLabel ?wikidataDescription ?hindi ?hindiLabel ?hindialtlabel ?hindiwikipedia ?tamil ?tamilLabel ?tamilaltlabel ?tamilwikipedia ?spanish ?spanishaltlabel ?spanishLabel ?pt ?ptLabel ?ptaltlabel ?kn ?knLabel ?knaltlabel ?de ?deLabel ?dealtlabel ?sa ?saLabel ?saaltlabel ?ml ?mlLabel ?mlaltlabel ?fr ?frLabel ?fraltlabel ?zh ?zhLabel ?zhaltlabel ?ICD_10 WHERE {
  ?wikidata wdt:P31/wdt:P279* wd:Q12136.
   OPTIONAL { ?wikipedia schema:about ?wikidata; schema:isPartOf <https://en.wikipedia.org/> }
   OPTIONAL { ?hindiwikipedia schema:about ?wikidata; schema:isPartOf <https://hi.wikipedia.org/> }
   OPTIONAL { ?tamilwikipedia schema:about ?wikidata; schema:isPartOf <https://ta.wikipedia.org/> }
   OPTIONAL { ?wikidata wdt:P494 ?ICD_10. }
  SERVICE wikibase:label {
    bd:serviceParam wikibase:language "en".

## Selecting the prefered label 
    ?wikidata skos:altLabel ?wikidataAltLabel ; rdfs:label ?wikidataLabel; schema:description  ?wikidataDescription          
  } 
   SERVICE wikibase:label {
    bd:serviceParam wikibase:language "hi".
## Selecting the prefered label
    ?wikidata skos:altLabel ?hindialtlabel .
    ?wikidata rdfs:label ?hindiLabel .
    ?wikidata schema:description ?hindi ;
  } 
  SERVICE wikibase:label {
    bd:serviceParam wikibase:language "ta".
## Selecting the prefered label
    ?wikidata skos:altLabel ?tamilaltlabel .
    ?wikidata rdfs:label ?tamilLabel .
    ?wikidata schema:description ?tamil ;
  } 
   SERVICE wikibase:label {
    bd:serviceParam wikibase:language "es".
## Selecting the prefered label
    ?wikidata skos:altLabel ?spanishaltlabel .
    ?wikidata rdfs:label ?spanishLabel .
    ?wikidata schema:description ?spanish ;
  } 
  SERVICE wikibase:label {
    bd:serviceParam wikibase:language "pt".
## Selecting the prefered label
    ?wikidata skos:altLabel ?ptaltlabel .
    ?wikidata rdfs:label ?ptLabel .
    ?wikidata schema:description ?pt ;
  } 
  SERVICE wikibase:label {
    bd:serviceParam wikibase:language "kn".
## Selecting the prefered label
    ?wikidata skos:altLabel ?knaltlabel .
    ?wikidata rdfs:label ?knLabel .
    ?wikidata schema:description ?kn ;
  } 
  SERVICE wikibase:label {
    bd:serviceParam wikibase:language "de".
## Selecting the prefered label
    ?wikidata skos:altLabel ?dealtlabel .
    ?wikidata rdfs:label ?deLabel .
    ?wikidata schema:description ?de ;
  } 
  SERVICE wikibase:label {
    bd:serviceParam wikibase:language "sa".
## Selecting the prefered label
    ?wikidata skos:altLabel ?saaltlabel .
    ?wikidata rdfs:label ?saLabel .
    ?wikidata schema:description ?sa ;
  } 
  SERVICE wikibase:label {
    bd:serviceParam wikibase:language "ml".
##  the prefered label
    ?wikidata skos:altLabel ?mlaltlabel .
    ?wikidata rdfs:label ?mlLabel .
    ?wikidata schema:description ?ml ;
  } 
  SERVICE wikibase:label {
    bd:serviceParam wikibase:language "fr".
## Selecting the prefered label
    ?wikidata skos:altLabel ?fraltlabel .
    ?wikidata rdfs:label ?frLabel .
    ?wikidata schema:description ?fr ;
  } 
  SERVICE wikibase:label {
    bd:serviceParam wikibase:language "zh".
## Selecting the prefered label
    ?wikidata skos:altLabel ?zhaltlabel .
    ?wikidata rdfs:label ?zhLabel .
    ?wikidata schema:description ?zh ;
  } 

}
```


### Disease: Restful URL
Click [here](https://query.wikidata.org/#SELECT%20DISTINCT%20%3Fwikidata%20%3FwikidataLabel%20%3Fwikipedia%20%3FwikidataAltLabel%20%3FwikidataDescription%20%3Fhindi%20%3FhindiLabel%20%3Fhindialtlabel%20%3Fhindiwikipedia%20%3Ftamil%20%3FtamilLabel%20%3Ftamilaltlabel%20%3Ftamilwikipedia%20%3Fspanish%20%3Fspanishaltlabel%20%3FspanishLabel%20%3Fpt%20%3FptLabel%20%3Fptaltlabel%20%3Fkn%20%3FknLabel%20%3Fknaltlabel%20%3Fde%20%3FdeLabel%20%3Fdealtlabel%20%3Fsa%20%3FsaLabel%20%3Fsaaltlabel%20%3Fml%20%3FmlLabel%20%3Fmlaltlabel%20%3Ffr%20%3FfrLabel%20%3Ffraltlabel%20%3Fzh%20%3FzhLabel%20%3Fzhaltlabel%20%3FICD_10%20WHERE%20%7B%0A%20%20%3Fwikidata%20wdt%3AP31%2Fwdt%3AP279%2a%20wd%3AQ12136.%0A%20%20%20OPTIONAL%20%7B%20%3Fwikipedia%20schema%3Aabout%20%3Fwikidata%3B%20schema%3AisPartOf%20%3Chttps%3A%2F%2Fen.wikipedia.org%2F%3E%20%7D%0A%20%20%20OPTIONAL%20%7B%20%3Fhindiwikipedia%20schema%3Aabout%20%3Fwikidata%3B%20schema%3AisPartOf%20%3Chttps%3A%2F%2Fhi.wikipedia.org%2F%3E%20%7D%0A%20%20%20OPTIONAL%20%7B%20%3Ftamilwikipedia%20schema%3Aabout%20%3Fwikidata%3B%20schema%3AisPartOf%20%3Chttps%3A%2F%2Fta.wikipedia.org%2F%3E%20%7D%0A%20%20%20OPTIONAL%20%7B%20%3Fwikidata%20wdt%3AP494%20%3FICD_10.%20%7D%0A%20%20SERVICE%20wikibase%3Alabel%20%7B%0A%20%20%20%20bd%3AserviceParam%20wikibase%3Alanguage%20%22en%22.%0A%0A%23%23%20Selecting%20the%20prefered%20label%20%0A%20%20%20%20%3Fwikidata%20skos%3AaltLabel%20%3FwikidataAltLabel%20%3B%20rdfs%3Alabel%20%3FwikidataLabel%3B%20schema%3Adescription%20%20%3FwikidataDescription%20%20%20%20%20%20%20%20%20%20%0A%20%20%7D%20%0A%20%20%20SERVICE%20wikibase%3Alabel%20%7B%0A%20%20%20%20bd%3AserviceParam%20wikibase%3Alanguage%20%22hi%22.%0A%23%23%20Selecting%20the%20prefered%20label%0A%20%20%20%20%3Fwikidata%20skos%3AaltLabel%20%3Fhindialtlabel%20.%0A%20%20%20%20%3Fwikidata%20rdfs%3Alabel%20%3FhindiLabel%20.%0A%20%20%20%20%3Fwikidata%20schema%3Adescription%20%3Fhindi%20%3B%0A%20%20%7D%20%0A%20%20SERVICE%20wikibase%3Alabel%20%7B%0A%20%20%20%20bd%3AserviceParam%20wikibase%3Alanguage%20%22ta%22.%0A%23%23%20Selecting%20the%20prefered%20label%0A%20%20%20%20%3Fwikidata%20skos%3AaltLabel%20%3Ftamilaltlabel%20.%0A%20%20%20%20%3Fwikidata%20rdfs%3Alabel%20%3FtamilLabel%20.%0A%20%20%20%20%3Fwikidata%20schema%3Adescription%20%3Ftamil%20%3B%0A%20%20%7D%20%0A%20%20%20SERVICE%20wikibase%3Alabel%20%7B%0A%20%20%20%20bd%3AserviceParam%20wikibase%3Alanguage%20%22es%22.%0A%23%23%20Selecting%20the%20prefered%20label%0A%20%20%20%20%3Fwikidata%20skos%3AaltLabel%20%3Fspanishaltlabel%20.%0A%20%20%20%20%3Fwikidata%20rdfs%3Alabel%20%3FspanishLabel%20.%0A%20%20%20%20%3Fwikidata%20schema%3Adescription%20%3Fspanish%20%3B%0A%20%20%7D%20%0A%20%20SERVICE%20wikibase%3Alabel%20%7B%0A%20%20%20%20bd%3AserviceParam%20wikibase%3Alanguage%20%22pt%22.%0A%23%23%20Selecting%20the%20prefered%20label%0A%20%20%20%20%3Fwikidata%20skos%3AaltLabel%20%3Fptaltlabel%20.%0A%20%20%20%20%3Fwikidata%20rdfs%3Alabel%20%3FptLabel%20.%0A%20%20%20%20%3Fwikidata%20schema%3Adescription%20%3Fpt%20%3B%0A%20%20%7D%20%0A%20%20SERVICE%20wikibase%3Alabel%20%7B%0A%20%20%20%20bd%3AserviceParam%20wikibase%3Alanguage%20%22kn%22.%0A%23%23%20Selecting%20the%20prefered%20label%0A%20%20%20%20%3Fwikidata%20skos%3AaltLabel%20%3Fknaltlabel%20.%0A%20%20%20%20%3Fwikidata%20rdfs%3Alabel%20%3FknLabel%20.%0A%20%20%20%20%3Fwikidata%20schema%3Adescription%20%3Fkn%20%3B%0A%20%20%7D%20%0A%20%20SERVICE%20wikibase%3Alabel%20%7B%0A%20%20%20%20bd%3AserviceParam%20wikibase%3Alanguage%20%22de%22.%0A%23%23%20Selecting%20the%20prefered%20label%0A%20%20%20%20%3Fwikidata%20skos%3AaltLabel%20%3Fdealtlabel%20.%0A%20%20%20%20%3Fwikidata%20rdfs%3Alabel%20%3FdeLabel%20.%0A%20%20%20%20%3Fwikidata%20schema%3Adescription%20%3Fde%20%3B%0A%20%20%7D%20%0A%20%20SERVICE%20wikibase%3Alabel%20%7B%0A%20%20%20%20bd%3AserviceParam%20wikibase%3Alanguage%20%22sa%22.%0A%23%23%20Selecting%20the%20prefered%20label%0A%20%20%20%20%3Fwikidata%20skos%3AaltLabel%20%3Fsaaltlabel%20.%0A%20%20%20%20%3Fwikidata%20rdfs%3Alabel%20%3FsaLabel%20.%0A%20%20%20%20%3Fwikidata%20schema%3Adescription%20%3Fsa%20%3B%0A%20%20%7D%20%0A%20%20SERVICE%20wikibase%3Alabel%20%7B%0A%20%20%20%20bd%3AserviceParam%20wikibase%3Alanguage%20%22ml%22.%0A%23%23%20%20the%20prefered%20label%0A%20%20%20%20%3Fwikidata%20skos%3AaltLabel%20%3Fmlaltlabel%20.%0A%20%20%20%20%3Fwikidata%20rdfs%3Alabel%20%3FmlLabel%20.%0A%20%20%20%20%3Fwikidata%20schema%3Adescription%20%3Fml%20%3B%0A%20%20%7D%20%0A%20%20SERVICE%20wikibase%3Alabel%20%7B%0A%20%20%20%20bd%3AserviceParam%20wikibase%3Alanguage%20%22fr%22.%0A%23%23%20Selecting%20the%20prefered%20label%0A%20%20%20%20%3Fwikidata%20skos%3AaltLabel%20%3Ffraltlabel%20.%0A%20%20%20%20%3Fwikidata%20rdfs%3Alabel%20%3FfrLabel%20.%0A%20%20%20%20%3Fwikidata%20schema%3Adescription%20%3Ffr%20%3B%0A%20%20%7D%20%0A%20%20SERVICE%20wikibase%3Alabel%20%7B%0A%20%20%20%20bd%3AserviceParam%20wikibase%3Alanguage%20%22zh%22.%0A%23%23%20Selecting%20the%20prefered%20label%0A%20%20%20%20%3Fwikidata%20skos%3AaltLabel%20%3Fzhaltlabel%20.%0A%20%20%20%20%3Fwikidata%20rdfs%3Alabel%20%3FzhLabel%20.%0A%20%20%20%20%3Fwikidata%20schema%3Adescription%20%3Fzh%20%3B%0A%20%20%7D%20%0A%0A%7D%0A%20%20%0A) to run this query on the Wikidata query service.

## Drug
#### Created by Pruthivrajan, Dheeraj Kumar
SPARQL query:
```
SELECT ?wikidata ?wikidataLabel ?wikipedia ?wikidataAltLabel ?wikidataDescription ?wikidataformule ?wikidatapicture ?hindi ?hindiLabel ?hindialtlabel ?hindiwikipedia ?tamil ?tamilLabel ?tamilaltlabel ?tamilwikipedia ?sanskrit ?sanskritLabel ?sanskritaltLabel ?sanskritwikipedia ?spanish ?spanishLabel ?spanishaltLabel ?spanishwikipedia ?urdu ?urduLabel ?urdualtLabel ?urduwikipedia  WHERE {
  ?wikidata wdt:P31 wd:Q12140;
    wdt:P274 ?wikidataformule;
    wdt:P117 ?wikidatapicture.
   OPTIONAL { ?wikipedia schema:about ?wikidata; schema:isPartOf <https://en.wikipedia.org/> }
   OPTIONAL { ?hindiwikipedia schema:about ?wikidata; schema:isPartOf <https://hi.wikipedia.org/> }
   OPTIONAL { ?tamilwikipedia schema:about ?wikidata; schema:isPartOf <https://ta.wikipedia.org/> }
  OPTIONAL { ?sanskritwikipedia schema:about ?wikidata; schema:isPartOf <https://sa.wikipedia.org/> }
  OPTIONAL { ?spanishwikipedia schema:about ?wikidata; schema:isPartOf <https://es.wikipedia.org/> }
  OPTIONAL { ?urduwikipedia schema:about ?wikidata; schema:isPartOf <https://ur.wikipedia.org/> }
  SERVICE wikibase:label {
    bd:serviceParam wikibase:language "en".

## Selecting the prefered label 
    ?wikidata skos:altLabel ?wikidataAltLabel ; rdfs:label ?wikidataLabel; schema:description  ?wikidataDescription          
  } 
   SERVICE wikibase:label {
    bd:serviceParam wikibase:language "hi".
## Selecting the prefered label
    ?wikidata skos:altLabel ?hindialtlabel .
    ?wikidata rdfs:label ?hindiLabel .
    ?wikidata schema:description ?hindi ;
  } 
  SERVICE wikibase:label {
    bd:serviceParam wikibase:language "ta".
## Selecting the prefered label
    ?wikidata skos:altLabel ?tamilaltlabel .
    ?wikidata rdfs:label ?tamilLabel .
    ?wikidata schema:description ?tamil ;
  } 
SERVICE wikibase:label {
    bd:serviceParam wikibase:language "sa".
## Selecting the prefered label
    ?wikidata skos:altLabel ?sanskritaltlabel .
    ?wikidata rdfs:label ?sanskritLabel .
    ?wikidata schema:description ?sanskrit ;
  } 
SERVICE wikibase:label {
    bd:serviceParam wikibase:language "es".
## Selecting the prefered label
    ?wikidata skos:altLabel ?spanishaltlabel .
    ?wikidata rdfs:label ?spanishLabel .
    ?wikidata schema:description ?spanish ;
  } 
  SERVICE wikibase:label {
    bd:serviceParam wikibase:language "ur".
## Selecting the prefered label
    ?wikidata skos:altLabel ?urdualtlabel .
    ?wikidata rdfs:label ?urduLabel .
    ?wikidata schema:description ?urdu ;
  } 
}
```
### Drug: Restful URL
Click [here](https://query.wikidata.org/#SELECT%20%3Fwikidata%20%3FwikidataLabel%20%3Fwikipedia%20%3FwikidataAltLabel%20%3FwikidataDescription%20%3Fwikidataformule%20%3Fwikidatapicture%20%3Fhindi%20%3FhindiLabel%20%3Fhindialtlabel%20%3Fhindiwikipedia%20%3Ftamil%20%3FtamilLabel%20%3Ftamilaltlabel%20%3Ftamilwikipedia%20%3Fsanskrit%20%3FsanskritLabel%20%3FsanskritaltLabel%20%3Fsanskritwikipedia%20%3Fspanish%20%3FspanishLabel%20%3FspanishaltLabel%20%3Fspanishwikipedia%20%3Furdu%20%3FurduLabel%20%3FurdualtLabel%20%3Furduwikipedia%20%20WHERE%20%7B%0A%20%20%3Fwikidata%20wdt%3AP31%20wd%3AQ12140%3B%0A%20%20%20%20wdt%3AP274%20%3Fwikidataformule%3B%0A%20%20%20%20wdt%3AP117%20%3Fwikidatapicture.%0A%20%20%20OPTIONAL%20%7B%20%3Fwikipedia%20schema%3Aabout%20%3Fwikidata%3B%20schema%3AisPartOf%20%3Chttps%3A%2F%2Fen.wikipedia.org%2F%3E%20%7D%0A%20%20%20OPTIONAL%20%7B%20%3Fhindiwikipedia%20schema%3Aabout%20%3Fwikidata%3B%20schema%3AisPartOf%20%3Chttps%3A%2F%2Fhi.wikipedia.org%2F%3E%20%7D%0A%20%20%20OPTIONAL%20%7B%20%3Ftamilwikipedia%20schema%3Aabout%20%3Fwikidata%3B%20schema%3AisPartOf%20%3Chttps%3A%2F%2Fta.wikipedia.org%2F%3E%20%7D%0A%20%20OPTIONAL%20%7B%20%3Fsanskritwikipedia%20schema%3Aabout%20%3Fwikidata%3B%20schema%3AisPartOf%20%3Chttps%3A%2F%2Fsa.wikipedia.org%2F%3E%20%7D%0A%20%20OPTIONAL%20%7B%20%3Fspanishwikipedia%20schema%3Aabout%20%3Fwikidata%3B%20schema%3AisPartOf%20%3Chttps%3A%2F%2Fes.wikipedia.org%2F%3E%20%7D%0A%20%20OPTIONAL%20%7B%20%3Furduwikipedia%20schema%3Aabout%20%3Fwikidata%3B%20schema%3AisPartOf%20%3Chttps%3A%2F%2Fur.wikipedia.org%2F%3E%20%7D%0A%20%20SERVICE%20wikibase%3Alabel%20%7B%0A%20%20%20%20bd%3AserviceParam%20wikibase%3Alanguage%20%22en%22.%0A%0A%23%23%20Selecting%20the%20prefered%20label%20%0A%20%20%20%20%3Fwikidata%20skos%3AaltLabel%20%3FwikidataAltLabel%20%3B%20rdfs%3Alabel%20%3FwikidataLabel%3B%20schema%3Adescription%20%20%3FwikidataDescription%20%20%20%20%20%20%20%20%20%20%0A%20%20%7D%20%0A%20%20%20SERVICE%20wikibase%3Alabel%20%7B%0A%20%20%20%20bd%3AserviceParam%20wikibase%3Alanguage%20%22hi%22.%0A%23%23%20Selecting%20the%20prefered%20label%0A%20%20%20%20%3Fwikidata%20skos%3AaltLabel%20%3Fhindialtlabel%20.%0A%20%20%20%20%3Fwikidata%20rdfs%3Alabel%20%3FhindiLabel%20.%0A%20%20%20%20%3Fwikidata%20schema%3Adescription%20%3Fhindi%20%3B%0A%20%20%7D%20%0A%20%20SERVICE%20wikibase%3Alabel%20%7B%0A%20%20%20%20bd%3AserviceParam%20wikibase%3Alanguage%20%22ta%22.%0A%23%23%20Selecting%20the%20prefered%20label%0A%20%20%20%20%3Fwikidata%20skos%3AaltLabel%20%3Ftamilaltlabel%20.%0A%20%20%20%20%3Fwikidata%20rdfs%3Alabel%20%3FtamilLabel%20.%0A%20%20%20%20%3Fwikidata%20schema%3Adescription%20%3Ftamil%20%3B%0A%20%20%7D%20%0ASERVICE%20wikibase%3Alabel%20%7B%0A%20%20%20%20bd%3AserviceParam%20wikibase%3Alanguage%20%22sa%22.%0A%23%23%20Selecting%20the%20prefered%20label%0A%20%20%20%20%3Fwikidata%20skos%3AaltLabel%20%3Fsanskritaltlabel%20.%0A%20%20%20%20%3Fwikidata%20rdfs%3Alabel%20%3FsanskritLabel%20.%0A%20%20%20%20%3Fwikidata%20schema%3Adescription%20%3Fsanskrit%20%3B%0A%20%20%7D%20%0ASERVICE%20wikibase%3Alabel%20%7B%0A%20%20%20%20bd%3AserviceParam%20wikibase%3Alanguage%20%22es%22.%0A%23%23%20Selecting%20the%20prefered%20label%0A%20%20%20%20%3Fwikidata%20skos%3AaltLabel%20%3Fspanishaltlabel%20.%0A%20%20%20%20%3Fwikidata%20rdfs%3Alabel%20%3FspanishLabel%20.%0A%20%20%20%20%3Fwikidata%20schema%3Adescription%20%3Fspanish%20%3B%0A%20%20%7D%20%0A%20%20SERVICE%20wikibase%3Alabel%20%7B%0A%20%20%20%20bd%3AserviceParam%20wikibase%3Alanguage%20%22ur%22.%0A%23%23%20Selecting%20the%20prefered%20label%0A%20%20%20%20%3Fwikidata%20skos%3AaltLabel%20%3Furdualtlabel%20.%0A%20%20%20%20%3Fwikidata%20rdfs%3Alabel%20%3FurduLabel%20.%0A%20%20%20%20%3Fwikidata%20schema%3Adescription%20%3Furdu%20%3B%0A%20%20%7D%20%0A%7D) to run this query on the Wikidata query service.

## Organization
#### Created by Vaishali Arora, Shweata N. Hegde and Dheeraj Kumar
SPARQL query:
```
#Funders
 SELECT DISTINCT ?Funder ?FunderLabel ?FunderDescription ?FunderAltLabel ?Country ?CountryLabel ?instanceofLabel ?crossrefid ?wikipedia WHERE {
   ?Funder wdt:P3153 ?crossrefid;
     wdt:P31 ?instanceof;
     wdt:P17 ?Country.
   OPTIONAL { ?wikipedia schema:about ?Funder; schema:isPartOf <https://en.wikipedia.org/> }
   SERVICE wikibase:label { bd:serviceParam wikibase:language "en". }
 }
 LIMIT 20000000
```
### Organization: Restful URL
- Click [here](https://query.wikidata.org/#%23Funders%0A%20SELECT%20DISTINCT%20%3FFunder%20%3FFunderLabel%20%3FFunderDescription%20%3FFunderAltLabel%20%3FCountry%20%3FCountryLabel%20%3FinstanceofLabel%20%3Fcrossrefid%20%3Fwikipedia%20WHERE%20%7B%0A%20%20%20%3FFunder%20wdt%3AP3153%20%3Fcrossrefid%3B%0A%20%20%20%20%20wdt%3AP31%20%3Finstanceof%3B%0A%20%20%20%20%20wdt%3AP17%20%3FCountry.%0A%20%20%20OPTIONAL%20%7B%20%3Fwikipedia%20schema%3Aabout%20%3FFunder%3B%20schema%3AisPartOf%20%3Chttps%3A%2F%2Fen.wikipedia.org%2F%3E%20%7D%0A%20%20%20SERVICE%20wikibase%3Alabel%20%7B%20bd%3AserviceParam%20wikibase%3Alanguage%20%22en%22.%20%7D%0A%20%7D%0A%20LIMIT%2020000000) to run this query on the Wikidata query service.
- **Refined Organization SPARQL query**. Click, [here](https://query.wikidata.org/#%23%20Organization%0ASELECT%20DISTINCT%20%3FOrganizationLabel%20%3FOrganization%20%3FCountry%20%3FCountryLabel%20%28GROUP_CONCAT%28DISTINCT%20%3FcrossrefidLabel%3Bseparator%3D%22%2C%22%29%20as%20%3FcrossrefIds%29%20%28GROUP_CONCAT%28DISTINCT%20%3FinstanceofLabel%3Bseparator%3D%22%2C%22%29%20as%20%3Fds%29%20%0A%0AWHERE%20%7B%0A%20%20%3FOrganization%20wdt%3AP3153%20%3Fcrossrefid%20.%0A%20%20%3FOrganization%20wdt%3AP31%20%3Finstanceof%20.%0A%20%20%3FOrganization%20wdt%3AP17%20%3FCountry%20.%0A%20%20%0A%20%0A%20%20SERVICE%20wikibase%3Alabel%20%7B%20bd%3AserviceParam%20wikibase%3Alanguage%20%22en%22.%20%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%3Fcrossrefid%20rdfs%3Alabel%20%3FcrossrefidLabel%20.%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%3FCountry%20rdfs%3Alabel%20%3FCountryLabel%20.%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%3Finstanceof%20rdfs%3Alabel%20%3FinstanceofLabel%20.%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%3FOrganization%20rdfs%3Alabel%20%3FOrganizationLabel%20.%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%0A%0A%7D%20%7D%0AGROUP%20BY%20%3FOrganization%20%3FOrganizationLabel%20%3FCountry%20%3FCountryLabel).

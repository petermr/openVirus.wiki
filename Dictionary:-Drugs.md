### Owner : 
Pruthivrajan
### Dictionary : Drugs
##  Overview:
Dictionary created using SPARQL query 
##  Procedure
1. Run SPARQL query using following command 
`SELECT ?moleculeLabel ?formule ?picture ?molecule ?moleculeAltLabel ?moleculeDescription ?wikipedia
 WHERE {
  ?molecule wdt:P31 wd:Q12140;
    wdt:P274 ?formule;
    wdt:P117 ?picture.
  SERVICE wikibase:label { bd:serviceParam wikibase:language "en, de". }
OPTIONAL { 				?wikipedia schema:about ?molecule .  				?wikipedia schema:inLanguage "en" . 				?wikipedia schema:isPartOf <https://en.wikipedia.org/> . } 
 }
ORDER BY (?moleculeLabel)
LIMIT 10000`
2. Downloaded the results from SPARQL endpoint.
3. Open the SPARQL results in notepad.
4. Commit the code in Github

***
### Dictionary : FDA Drugs
### Overview:
 1.  Dictionary created with list of FDA approved drugs. Which has 8000+ drugs name in it. And also updated https://github.com/petermr/openVirus/blob/master/dictionaries/FDA%20Drug/drug.xml

 * Corpus ran on the query of viral epidermic and extracted 1000+ papers. All papers where ami sectioned and ami search. 
 * list of drug occurring in those corpus paper and frequency has been tabulated. 
 * Tabulated resuts: *file:///C:/Users/admin/viralepi1/full.dataTables.html
                     * file:///C:/Users/admin/viralepi2/full.dataTables.html
                     * file:///C:/Users/admin/viralepi3/full.dataTables.html
                     * file:///C:/Users/admin/viralepi4/full.dataTables.html
### Find here : 
 https://github.com/petermr/openVirus/blob/master/dictionaries/test/Drugs.xml
## Source : 
   FDA drug list
***

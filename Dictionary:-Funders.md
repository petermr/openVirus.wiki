### Owner : 
Vaishali Arora
### Dictionary : 
Funders
### Find here : 
 https://github.com/petermr/openVirus/blob/master/dictionaries/funders/funders.xml
### Source : 
https://github.com/petermr/openVirus/blob/master/dictionaries/funders/funders_dictionary.md

### Blocked on : 

I need the syntax for converting the **SPARQL.xml file to the ami dictionary format.** [similar to the one for dictionary drug (`amidict -vv --dictionary drug --directory dict --input drugs.sparql.xml create --informat=wikisparqlxml --sparqlmap wikidata=molecule,term=moleculeLabel,name=moleculeLabel,description=moleculeDescription,wikipedia=wikipedia,_picture=picture,_formula=formule --synonyms=moleculeAltLabel)]`

My SPARQL dictionary funder is committed here : https://raw.githubusercontent.com/petermr/openVirus/master/dictionaries/funders/sparql%20(6)

Attributes in my SPARQL dictionary : 


        ` <head>`
		`<variable name='item'/>`
		`<variable name='Crossref_funder_ID'/>`
		`<variable name='Crossref_funder_IDLabel'/>`
		`<variable name='country'/>`
		`<variable name='countryLabel'/>`
		`<variable name='funder'/>`
		`<variable name='funderLabel'/>`
	`</head>`
amidict -vv --dictionary drug --directory dict --input drugs.sparql.xml create --informat=wikisparqlxml --sparqlmap wikidata=molecule,term=moleculeLabel,name=moleculeLabel,description=moleculeDescription,wikipedia=wikipedia,_picture=picture,_formula=formule --synonyms=moleculeAltLabel
### Owner : 
Vaishali Arora
### Dictionary : 
Funders
### Find here : 
 https://github.com/petermr/openVirus/blob/master/dictionaries/funders/funders%20(1).xml


### Source : 
https://github.com/petermr/openVirus/blob/master/dictionaries/funders/funders_dictionary.md

### Blocked on : 

I need the syntax for converting the **SPARQL.xml file to the ami dictionary format.** 

My SPARQL dictionary funder is committed here : https://raw.githubusercontent.com/petermr/openVirus/master/dictionaries/funders/sparql%20(6)

This is good. Suggest it is renamed to something like:
https://raw.githubusercontent.com/petermr/openVirus/master/dictionaries/funders/results.sparql.xml

(Always try to add the file extension if possible)

Attributes in my SPARQL dictionary : 

```
         <head>
		<variable name='item'/>
		<variable name='Crossref_funder_ID'/>
		<variable name='Crossref_funder_IDLabel'/>
		<variable name='country'/>
		<variable name='countryLabel'/>
		<variable name='funder'/>
		<variable name='funderLabel'/>
	</head>
```


*Can you find a way of extracting the funder 


Me: @PMR it is there in FunderLabel.
This query does fetch names of the funders.

```
#Funders
SELECT ?FunderLabel ?Country ?CountryLabel ?instanceofLabel  ?Funder ?crossrefid  WHERE {
  ?Funder wdt:P3153 ?crossrefid .
  ?Funder wdt:P31 ?instanceof .
  ?Funder wdt:P17 ?Country .
  
 
  SERVICE wikibase:label { bd:serviceParam wikibase:language "en". }
}
LIMIT 20000000
```

### I tried this syntax to convert  SPARQL to ami format:


`amidict -vv --dictionary funders --directory dict --input funder.sparql.xml create --informat=wikisparqlxml --sparqlmap wikidata=item,funder_ID=Crossref_funder_ID,name=Crossref_funder_IDLabel,country=country,countryLabel=countryLabel,funder=funder,funderLabel=funderLabel`


**After running this command, the commandLine says :**

`Specific values (DictionaryCreationTool)`
`================================`
`names [FunderLabel, Country, CountryLabel, instanceofLabel, Funder, crossrefid]`
`results 17480`
`java.lang.NullPointerException`
        `at org.contentmine.ami.tools.dictionary.DictionaryCreationTool.addMappedFieldsToDictionary(DictionaryCreationTool.java:619)`

Thanks. 
I think you have an old version of AMIDict. Please use todays.

        `at org.contentmine.ami.tools.dictionary.DictionaryCreationTool.addWikidataID(DictionaryCreationTool.java:609)`
        `at org.contentmine.ami.tools.dictionary.DictionaryCreationTool.readSparqlXml(DictionaryCreationTool.java:463)`
        `at 
...`


 


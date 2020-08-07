### Owner : 
Vaishali Arora
### Dictionary : 
Funders
### Find here : 
 https://github.com/petermr/openVirus/blob/master/dictionaries/funders/funders.xml

**PMR: this has got corrupted, DELETE**

### Source : 
https://github.com/petermr/openVirus/blob/master/dictionaries/funders/funders_dictionary.md

### Blocked on : 

I need the syntax for converting the **SPARQL.xml file to the ami dictionary format.** 

My SPARQL dictionary funder is committed here : https://raw.githubusercontent.com/petermr/openVirus/master/dictionaries/funders/sparql%20(6)

This is good. Suggest it is renamed to something like:
https://raw.githubusercontent.com/petermr/openVirus/master/dictionaries/funders/results.sparql.xml

(Always try to add the file extension if possible)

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

Good. (BTW you can quote all of this with triple backquotes at the top and the bottom).

*Can you find a way of extracting the funder 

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

I tried SPARQL2ami conversion by another way too :

* Downloaded the .json file of your SPARQL query results and save it in your directory.
* Go to the command prompt and use the command : `amidict -v --dictionary funders --directory mydictionaries --input funders.json create --informat list --outformats xml,html --wikilinks wikipedia, wikidata`
* Output will give you dictionary in both xml and html formats in the directory you provided.

*Stick with the XML*

 


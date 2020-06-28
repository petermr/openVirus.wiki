# What drugs are used in viral epidemics?
## owner: 
**Pruthiv Rajan**
## collaborators:

## miniproject summary
**Objective :**
 1. The goal is to find out "the drugs which are used to treat viral diseases and their local name in different countries "
 2. Insight many drugs has been reported that they are used to "treat only the symptoms caused by viral infection or diseases than viral infection". In an account of it studying the purpose of drugs and their drugs action.    

**Methodology :**
 1. Creating dictionaries 
 2. Binary classification
 3. Sectioning 
 4. Finding local drugs in countries 
 5. Drug action

## corpora
 * To begin with the communal corpus called `epidemic50noCov `of 50 articles of viral epidemics has been created.
 * Later expanding the search a new corpus consisting of 950 papers and then shall be created using the drugs dictionary.

## dictionaries
  Drugs dictionary a test dictionary was created with list of 10 viral drugs list.
reference: https://github.com/petermr/openVirus/blob/master/dictionaries/test/Drugs.xml 
**(PMR: what is the provenance? there are many more antiviral drugs)**

## software
 * `ami `for dictionaries and sectioning. 
 * `ami/SPARQL` for the creation of dictionaries.
 * `Python`, `R `related software for data analysis. 

## constraints
These are pharmaceutical drugs with INN names, not biologic or natural. 
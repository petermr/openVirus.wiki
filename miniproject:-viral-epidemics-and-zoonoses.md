# Which Viral Zoonoses lead to Viral Epidemic?

![Webp net-resizeimage](https://user-images.githubusercontent.com/67418325/87243572-b61ef300-c454-11ea-9a82-f8e27e853c4d.png)

## Owner
SANA SAIFI 

## Background
Zoonoses are diseases transmissible from animals, to Humans. Both new and old viral zoonoses are important in emerging and reemerging virus diseases leading to a epidemic. Scientists estimate that more than 6 out of every 10 known infectious diseases in people can be spread from animals, and 3 out of every 4 new or emerging infectious diseases in people come from animals.

## Mini Project Summary 

**OBJECTIVE**

This Mini Project is set to find, How and which zoonotic diseases lead to the Viral Epidemic.

**METHODOLOGY**

◾ Using the communal corpus `Viral Epidemic` on 50 articles.

◾ Binary Classification based on various parameters- related to viral epidemic or not, funders named or not, country mentioned or not and so on.

◾ Re-run the query to get a corpus of 950 articles on the same.

◾ Create a dictionary on zoonotic diseases, specifically related to the Mini Project.

◾ Sectioning the papers on the basis of the diseases related to animals. 

**PROGRESS**

◾ Spreadsheet of 50 articles classified into the subcategories of viruses, funders, countries, year of publish, testing and tracing, and type of paper is done.

## Corpora

◾ Initially the communal corpus of 50 articles on `viral epidemics`.

                    getpapers -q viral epidemics -k 950 -o viral epidemics -x -p


◾ Next, a new corpus of 950 articles using the Dictionary _Zoonoses_.

◾ Downloaded the corpus of 950 articles using getpapers with the syntax:

                    getpapers -q "Zoonoses in Viral epidemics" -k 950 -o viral epidemics -x -p

## Software Used:

◾ `nodejs` `nvm` for installing _get papers_

◾ `getpapers` for retrieving papers in new corpora.

◾ `ami` for sectioning and searching.

◾ `amidict` will be used for creating dictionaries, search and sectioning.

◾ `R` for data analysis / `KNIME` 


***
 ![#f0b215](https://via.placeholder.com/15/FFFF00/000000?text=+) **NOT STARTED** : sectioning of papers 

![#c5f015](https://via.placeholder.com/15/c5f015/000000?text=+) **STARTED** :  dictionary   

![#f0b215](https://via.placeholder.com/15/f03c15/000000?text=+) **BLOCKED** : .

![#1589F0](https://via.placeholder.com/15/1589F0/000000?text=+) **FINISHED** : downloading and installing get papers, manual classification, list of zoonotic diseases, installing ami, getpapers, maven, jdk.



***


# What diseases co-occur with viral epidemics?

## owner: 
Priya
## collaborators:

## miniproject summary
#### proposed activities
* Use the communal corpus `epidemic50noCov` articles.
* Scrutinizing the 50 articles to know the true positives and false positives, that is, whether the articles are about viral epidemic or not.
* Using `ami search` to find whether the articles mentioned any comorbidity in a viral epidemic or not.
* Refining and rerunning the query to get a corpus of 950 articles. 
* Sectioning the articles using `ami:section` to extract the relevant information on comorbidity. Annotating with dictionaries to create ami DataTables.
* Using relevant ML technique for the classification of data whether the articles are based on viral epidemic and the diseases/disorders that co-occur.

#### outcomes
* A spreadsheet as well as a graph will be developed based on the comorbidity during a viral epidemic and their count.
* Development of the ML model for data classification on accuracy.

## corpora
* Initially the communal corpus `epidemic50noCov` will be used.
* Later a corpus of 950 articles will be created.

## dictionaries
* Disease

## software
* AMI for creating and using dictionaries, sectioning.
* SPARQL for creating dictionaries.
* KNIME for workflow and analytics.
* Python and relevant libraries for ML and data visualization.

## constraints



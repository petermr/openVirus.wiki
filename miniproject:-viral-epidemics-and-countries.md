# What countries do viral epidemics occur in?

## owner:  
Ambreen H
## collaborators:

## miniproject summary

**proposed activities**
1.	Use the communal corpus of 50 articles on _viral epidemics_. 
2.	Meticulously scrutinize the corpus to detect true positives and false positive articles ie whether the articles are really on viral epidemics or not
3.	Refine and rerun the query to create a corpus of 950 articles. This shall be the dataset for further metanalysis. 
        * Create the **country dictionary** using `amidict`
4.	Using ami search to get information about the countries where such epidemics are most likely to occur. 
5.	Test sectioning on `epidemic50noCov/` to extract only those modules where the information about countries is most likely to be present. Annotation with dictionaries to create ami dataTables shall also be done.
5.	For ML techniques this shall be split into training, validation and test sets.
6.	Use relevant machine learning techniques for the classification of data based on whether the papers are related to viral epidemics and the countries where the viral epidemics were reported. This shall primarily be done using Python. 
7.	The model shall be validated using the accuracy obtained when testing it upon the test data.  

**outcomes**
1. Development of relevant spreadsheets as well as graphs with regards to the countries where the viral epidemics were reported and their respective frequencies. 
2. Development of the ML model for data classification having acceptable accuracy


## corpora
1. Initially the communal corpus of 50 articles on viral epidemics
2. Later a new corpus consisting of 950 papers shall be created using the country dictionary. 

## dictionaries
* country dictionary

## software
1. ami for the creation of corpus, use of dictionaries, sectioning
2. ami/SPARQL for the creation of dictionaries 
3. Python and relevant libraries (Keras, TensorFlow, NLP, etc) for ML and data visualization (NumPy, Matplotlib, Seaborn, ggplot, etc)

## constraints
Time would be a major constraint since this must be completed within a maximum period of 6 weeks.


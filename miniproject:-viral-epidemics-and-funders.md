
***
# What organisations fund research on viral epidemics?

## owner: 
Vaishali Arora

***

## collaborators:
Simranleen Singh

***

## Miniproject summary:
* The scientific objective is to find out which are the most active funders to Viral Epidemic research.
* To retrieve the valuable information about them from the Scientific Literature.  

***


## Methodology:
* Using the communal corpus `Epidemic50noCov` on 50 articles.
* Subjecting them to binary Classification based on various parameters- related to viral epidemic or not, funders named or not and so on.
* Rerunning the query to get a corpus of 950 articles.
* Work on sectioning to filter the module of Acknowledgement or Funding in the paper, as it is the sole part of a scientific paper where Funders are more likely to occur.
* Using Machine Learning tools for entity extraction so that we can look for particular and very specific phrases, words and regex in those scientific papers.
* Subjecting the spreadsheets to analysis in order to find which funders are the most active.  

***

 


## corpora:
* Initial Commmunal Corpus named `Epidemic50noCov `for 50 articles.
* Next, a new corpus of **950 articles** using the Dictionary funders.
* Downloaded the corpus of 950 articles using getpapers with the syntax:

  ` getpapers -q "Funders in Viral epidemics" -p -k 950 -o mycorpus`

***




## dictionaries
* Dictionary funder :   https://github.com/petermr/openVirus/blob/master/dictionaries/test/funder.xml
 How I created the dictionary? What source did I use? Overview to my dictionary?

   https://github.com/petermr/openVirus/blob/master/dictionaries/funders/funders_dictionary.md

***

# software:
1. `ami` for the creation of dictionary, sectioning for precision:**


   * To download my corpus of 950 articles in XML format in the directory miniproject.
   * Open the Command Prompt and give the syntax: 
          `getpapers -q "Funders in viral epidemics" -o miniproject -f mycorpus/log.txt -k 950 -x -p`
   * To divide the content of your papers into sections, again open the Command Prompt and give the syntax: 
             `ami -p miniproject section`
   * This will create a subfolder of sections in each folder of the scientific paper which is there in your directory.
   * Open the folder **sections**, you will get **subfolders** as - Front, Body, Back, etc. 
   * This completes the sectioning part of my project.

2.  `ami search`ing done, full.data.tables created for the dictionary funder.
3. `KNIME` for machine learning and data mining.
4. `R` for analysis and to display the results graphically.

***

## Committing the corpus 950 using Github desktop :

* Installed Github desktop from : https://desktop.github.com
* Cloned the repository openVirus into my system using Gitbash commandline : git clone https://github.com/petermr/openVirus.git
* Open the folder where you want to upload your **CProject**.
* Paste your project to the folder in **openVirus repository**(our remote repository) where you want to commit the files.
* Open the Github desktop.
* Go to '**File**', then '**Add Local Repository**'.
* Now, choose the openVirus repository from your system.
* Add a commit message and go to '**Commit to master**'.
* After committing, go to '**Push to origin**'.
* After completion of pushing the repository, your uploaded files can be viewed on the Github repository.


***

## Blockers:
 * ** _Cooccurrence folder** came out empty even after successful run of `ami search ` when run with funders and country dictionary but successfully created full.data.tables

** PMR the file should be **`full.dataTables.html`** - the precise names matter. Check that you have the former**

**PMR: Did you get populated columns for `country` and `funders` in your `full.dataTables.html` ?**  
----------------Yes, they are pretty much populated.-------------------------------------------

***

## Software usage: 

1. Core softwares:

  * Node
  * getpapers
  * Java jdk
  * Maven
  * ami
2. Optional softwares:

  * KNIME
  * R graphics
  * Github desktop
 
## Constraints:


***

**NOT STARTED:**
* Binary classification using `KNIME`

**STARTED**:
* Working on usage of` KNIME `by looking into YouTube tutorials
* Maintaining the dictionary FUNDERS so that merging of the dictionaries could become easier

**BLOCKED:**
* Amisearch "_cooccurrence" not showing any data.
* SPARQL2ami conversion of dictionary funder

**FINISHED:**
* Creating the corpus 950
* Ami search on the corpus 950
* Sectioning the corpus 950
* Creating the ami dictionary funder
* Creating the SPARQL dictionary funder
* Manual binary classification of corpus 50 "EpidemicnoCov50" 
* Corpus 950 released
* Dictionary funder released

***

***


# Summary
## Submitted by-
   Simranleen Singh
***

## Introduction:
* Under this project we are collecting useful data from authentic and global websites which are easily accessible and tabulating data so that it is clear to all that visits it.
* My miniproject is on Viral Epidemic and funders. So, It will be dealing with all the Funders from all over the world that provide funds to viral epidemic.
***

## Preliminary work:
* My work would be first downloading useful software which will provide me easy access to the data which i am looking for and i will be able to download it and seggregate it whether it is useful to me or not.
* initially I have to installed node for the framework of installing other softwares.
* One of them is getpapers using the link and information provided by my mentor(given below in the reference)
Reference : https://github.com/petermr/tigr2ess/blob/master/installation/INSTALLATION.md
***

### Installation of getpapers:
Getpapers is a necessary software for this project as we have to download papers(of our need and subject) several paper in one go and here Getpapers helps us downloading that. 
***

## Blockers:
Installing getpapers.
***

### Current work
Currently i am maintaining the dictionary of funders manually till my issue get solved.


                                   ***************Further work will be updated soon.***************

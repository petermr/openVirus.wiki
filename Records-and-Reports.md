#### Meeting Record I

#### Date 
1st june 2020 Monday

#### Partcipants
P+K+PMR

#### Key points
- Discussion about the agenda behind openVirus , to build a system so that anybody can understand the science behind the current pandemic
- To write and document everything for InternX
- Installation of `ferret` to retrieve papers from `medrxiv` 
- To document a wiki about 'how to get started with `ferret` '
- To create a 'hello mask' program for `ferret` 


#### Meeting Record II

#### Date
4th June 2020 Thursday

#### Participants
PMR+G+P+K+Pruthiv

#### Key Points
- Introduction to the "standup" routine followed by P+K
- Introduction given to Pruthivrajan and brief overview of his role in project
- Run `getpapers` to collect 200 papers on viral epidemics
- Discussion on installation and running of `ami`
- Search with `ami` using country disease funders
- To read TIGR2ESS on using dictionaries
- To read about Wikidata
- The current team goal is to run `ferret` against `medrxiv` and retrieve papers from it


#### Agenda
* welcome to Pruthivrajan and brief overview of his role in project
* record of last meeting (June 1 Monday) 
* "standup" (2 mins each, P and K). See https://en.wikipedia.org/wiki/Stand-up_meeting#Software_development 
  This is a *no-blame* experiment. Let's see how it goes. The current "goal" is to get Ferret running against `medrxiv`


#### Meeting Record III

#### Date 
8th June 2020 Monday

#### Participants
P+K+PMR+PR+G+Ambreen


#### Agenda
1. Welcome to new members
2. Allocation of regular responsibilities
3. Standup (for those present last meeting)
what did you do in the last 4 days that helped the team ?
what are you going to do in the next 3 days that helped the team?
are you blocked on anything?
4. Record of last meeting
5. Priorities:
- installing and running `ami`
- management of dictionaries (one per member)
- documenting
- potential miniprojects
6. Testing `medrxiv` on `getpapers` and comparing with `ami download`

#### Key Points
- General instructions given to all about Gitanjali maam being the Personal and Academic Manager for the interns. And PMR being the Project Manager of openVirus.
- Welcome new intern Ambreen 
- Standup by P+K+Pruthiv and introduction by Ambreen
- We are going to have Hello Mask program for `getpapers` and `ami` of 100 papers 
- Work assigned to each intern
   * Kareena- Meeting record and documentation
   * Ambreen- beta testing
   * Rajan- Technical support for organising biweekly meetings
   * Priya- ????
- All interns should documents their 100 papers on viral epidemics on wiki in a paragraph
- Current goal is to install and run `ami` 
Followed by allocation of different project dictionaries to all. One per member.
- Aim to start "miniprojects" - where different viral epidemics will be given to all of us for documentation , process called "SCOPING"
- Retrieve papers from `medrxiv` using `getpapers` by creating a query on PMC so that only `medrxiv` papers are downloaded.
- Everyone must run `git` . Required for running `ami` 
Install `ami` using `git` 
- Clone the new `ami` repository 
- Dictionaries assigned: Create a Wiki of your dictionary.
* `countries` (Ambreen)
* `diseases` (Priya)
* `viruses` (Kareena)
* `drugs` (Rajan)
* `funders` (PMR) 


#### Meeting Record IV

#### Date
11th June 2020 Thursday

#### Participants
PMR+P+K+Pruthiv+Ambreen

#### Agenda

1. Allocation of regular responsibilities
2. Standup (for those present last meeting)
what did you do in the last 4 days that helped the team ?
what are you going to do in the next 3 days that helped the team?
are you blocked on anything?
3. Record of last meeting
4. Priorities:
- everyone able to install  and run `getpapers`
- installing and running `amisearch` with builtin dictionaries
- running `amisearch` with local dictionaries
- creating dictionaries with `amidict` from lists, wikipedia categories



#### Key Points
- Welcome new intern- Vaishali 
- Work assigned to Priya- Support for new interns
- Discussion on running `getpapers` to retrive papers from `medrxiv` 
- Running `maven` to build `ami` 
- Issues faced by interns while running `ami` after building it succesfully , documentation error
" How to run `ami` on output of `getpapers` ?" 
Report your issues well so that you can receive accurate guidance.
How to report problems;
* what were you trying to do?
* what did you do?
* what happened? 
* your assessment of the problem

- Document your installation steps followed by usage and also issues, if any on the Wiki
- CProject directory and its relation with `getpapers` FAQ taken up by Ambreen
- Explanation of a dictionary given by PMR , "Ocimum sanctum" in reference to TIGR2ESS. Introducton to 'xml' markup language and other components such as 'elements', 'attributes' and Q number for wikidata
- Next task
1. Go to the TIGR2ESS tutorials and read about dictionaries. "What do dictionaries do?"
2. Try and bring the tutorials across to viral epidemics in openVirus. Search briefly about your particular dictionary. Write your own idea about your dictionary. "What does your dictionary do?" "How do you use it?" 
3. Install and run `ami` and search about your dictionary through it.

#### Meeting Record V 

#### Date 
15th June 2020 Monday

#### Participants
PMR+P+K+Pruthiv+Ambreen+Vaishali

#### Agenda 
1. Allocation of regular responsibilities
2. Standup (for those present last meeting)
- what did you do in the last 4 days that helped the team ?
- what are you going to do in the next 3 days that helped the team?
- are you blocked on anything?
3. Record of last meeting
4. Update on bringing Vaishali into synchronization for the project 
- Dictionary assigned - ????
5. Priorities:Each intern will have particular responsibility for:
* a dictionary
* a exploration / project 

DICTIONARY
Most of you will have a nearly correct dictionary, but it will need cleaning and updating. The tasks include:
* checking title of dictionary is the same as filename (else it will fail)
* for each entry:
- checking that Wikipedia links are present
- checking Wikidata links
- checking that term is a useful noun of phrase
Much of this can be done automatically

PROJECT
This project is primarily to test the software. DO NOT ASSUME THE RESULTS ARE MORE GENERALLY USEFUL (i.e. don't tell the world you have made a medical breakthrough - we don't have enough data or knowledge.)
The project consists of: 
* creating a query, running it, and refining the query iteratively.
* downloading up to 1000 articles (your CProject)
* searching them with 3-6 dictionaries for co-occurrence
* manually evaluating how useful co-occurrence is
* refining dictionaries
* repeat

#### Key Points
1. Dictionary assigned to Vaishali- 'funders'
2. Discussion on INYAS and interns who will be joining us.
3. Review of the individual tasks, Interns to come up with their own dictionaries and projects.
4. Dictionaries:
- Creating your own dictionary and provide answers to "How many entries does your dictionary have?" "Where was it created from?" Each Intern should have AUTHORITY for their dictionary. For eg: country - ISO
- However, one issue we all may face is SYNONYMS, each term in the dictionary has potential for synonyms such as UK/ England/ Democratic Republic of Great Britain. Wikidata may solve this issue.
- All the dictionaries to be placed here https://github.com/petermr/openVirus/tree/master/dictionaries 
Everyone to create your dictionary folder in it. ( One folder per dictionary lower case names) 
- "Why are we creating dictionaries?" FAQ taken up by Vaishali. "How can we update the dictionaries"? FAQ by Ambreen. You can edit these in the FAQ page.
5. Projects
- Each intern to think and decide of a project which relates to viral epidemics for your use. (Personal interest) https://github.com/petermr/openVirus/tree/master/miniproject
for example: face masks in viral epidemics, 
drugs used in viral epidemics, 
vaccines and viral epidemics, 
organizations and funders in viral epidemics, 
timeline of usage of dictionary terms in scholpub (cf Google trends). 
- Create a new dictionary for your project
- To create your project, you will need indexing, information retrieval and information extraction
- Indexes to be used `solr` `lucene` `ami` 
6. Next tasks:
- Create your dictionary folders in the link given above. 
- Download and mechanically upload your search query results. You can create, read, update, delete and tidy up your dictionaries.
- Decide a particular project you would like to work on. 


#### Meeting Record VI

#### Date
18th June 2020 Thursday

#### Participants
PMR+P+K+Pruthiv+Ambreen+Vaishali

#### Agenda 
1. Allocation of regular responsibilities
2. Standup (for those present last meeting)
- what did you do in the last 4 days that helped the team ?
- what are you going to do in the next 3 days that helped the team?
- are you blocked on anything?
3. Record of last meeting
4. KARYA students
5. Priorities:
- Scientific Strategy.
- General principles for what we hope to do. Systematic reviews, Discovery of hidden knowledge.
- Projects. Formalize titles and project owners
- Technology . `amidict`, `SPARQL`
- Machine Learning.








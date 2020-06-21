I would like to put out one or more blogposts about openVirus. The first with the angle of innovating Open Science systems in relationship to COVID-19. This is for GenR a blog I edit and we are running a theme along these lines, the blogpost can also be posted on FORCE11 as there is an invitation to do this. See GenR theme call: https://genr.eu/wp/covid-19-and-innovating-open-science-systems/

The idea is that this a post open to all on openVirus.

I need to do this first one quite quickly as there are two online conferences next week. So want to publish Tuesday 23 before 10am CEST.

But we can do more, and of different lengths.

## What needs to be done?

*  Collect ideas for blog post
*  Write blog post - word length of 800 words is good
*  Review blog post
*  Publish

## An outline

*  What is the overall innovation and then some specific examples
*  Describe the openVirus project
*  Give a timeline and motivation
*  Invitation to get involved
*  Include the mini project - https://github.com/petermr/openVirus/tree/master/miniproject

### Innovation

* bioRxiv in Citizen Health Search (CHS)? - can this be used. 

### openVirus

openVirus - Scientific Knowledge for citizens in the time of COVID. A new knowledgebase by/for citizens.

'The software will demonstrate how we can search in future'

The Ebola paper: A serological survey on viral haemorrhagic fevers in liberia - https://doi.org/10.1016/S0769-2617(82)80028-2, 1982 

Ebola, Liberia 

Explain what openVirus does: 

Mining:

* build scrapers or API query tools for Openly readable sources.
* query or scrape user questions
* download raw content (PDF, HTML, images) - 10 - 10,000 articles
* clean and semantify
* annotate with dictionaries
* expose, analyze, display

tools: 

* framework: ami + CProject data
* scrapers: getpapers, Ferret, curl, scrapy
* cleaners: PDFBox, Tidy/Jsoup, etc. Grobid
* transformers: xml2html, ami ocr, KNIME
* dictionaries: ami dictionary
* indexing and annotation: Solr, ami
* Analysis and display: R, KNIME

Sources: EuropePMC, biorxiv and medrxiv, DOAJ, EThOS, Redalyc (MX)

### timeline

### Invite

Join us! Testers, graphics, software, queries, scraper, and documenting.

### Miniproject

***

## Write the blogpost here in MD:

openVirus is innovating new types of search for research literature using data mining technologies to enable citizens to make use of scientific knowledge. The COVID-19 pandemic has created a variety of crises - health and economic being the most obvious. The vast majority citizens working in these areas are locked out of accessing scientific literature - if a doctor had a question about 'social distancing' they would only find 5% (21,919) of research papers as open access (Murray-Rust 2020), the rest (426,613) are paywalled.

It is worth noting that the right to data mine paywalled research is permitted under EU copyright, although publishers are hostile to upholding this legal right and are know to take punitive action to prevent it - like completely disconnecting paying clients. With the COVID-19 crisis Open Science is now on the public's radar and all stakeholders involved in scholarly communications are going to need to make themselves relevant to the crisis or face a reckoning down the line.

openVirus works by speedily downloading full text papers from open repositories at a rate of fifty papers a second, then searching those papers on your local machine with 'dictionaries', that you build or use from others, based on Wikidata's 50 million items. **[I need an example here to make it relevant to the reader about annotation]**. Why this is a new type of search is important is that the scientific knowledge can be put into action, allowing someone - a citizen outside of academia - to share research related to an idea they are working on with others, which importantly is still linked and identified with its source say EPMC.

The project uses a software framework called ContentMine as a foundation for data mining, interfacing Wikidata to add semantic enrichment, and a variety of other frameworks for other dedicated tasks. The technology is being rapidly developed and is designed to be put in the hands of the public, but also serves a purpose for a wide set of communities: research repositories looking to service clients, or researchers needing to speed-up scoping on literature reviews.

At the start of the COVID-19 pandemic openVirus sprung into action as an open research project on GitHub and Slack. Currently there are thirty-eight members working globally and there is an open invitation for anyone to get involved. 

EUvsVirus, BL project. 

About the 'miniproject'. 100 words  

Mention 'bioRxiv in Citizen Health Search (CHS)' as it illustrates the potential.

Maybe add right to mine

### References

Murray-Rust, Peter. ‘OpenVirus - Tools for Discovering Literature on Viruses’. Science, 28 May 2020. https://www.slideshare.net/petermurrayrust/openvirus-tools-for-discovering-literature-on-viruses/6?src=clipshare.

***

Upload previous presentation slides to Zenodo COVID community - currently offline 20.6 https://zenodo.org/communities/covid-19/

* EU Virus hack
* Pubfest
* Summer school


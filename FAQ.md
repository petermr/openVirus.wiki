Please leave your questions and answers here....
*We can only answer questions about software and the scientific literature on viruses, epidemics, etc.* If you want general knowledge go to Wikipedia (I do!).

## what's the software?
* getpapers queries scientific repositories
* quickscrape scrapes publisher and other sites
* ami is a novel toolkit for collecting, transforming, indexing, sectioning, searching, and re-using scientific documents.

## where can I get the software?
* https://github.com/contentmine/getpapers
* https://github.com/contentmine/quickscrape
* https://github.com/petermr/ami3

## how can we run it?
You need your own machine with install permissions, and understand commandlines. `getpapers` and `quickscrape` need Node.js and have installation instructions. `ami3` is a Java toolkit. At present you download a JAR file (https://github.com/petermr/tigr2ess gives instructions on installation and running. ) We will have later JAR files.

## what help do you want?
* scraping, web stuff (Javascript, Node, REST)
* Academic and scholarly publishing, publisher sites, repositories.
* document transformation. HTML, XML/XSLT, JATS, PDF, Pandoc, etc.
* text searching.
* documentation and tutorials. 
* liaison.
* Spanish (we are starting to index Redalyc, LatinAmerica)
* Wikimedia, SPARQL
* workflows, packaging and distribution
* community engagement and management.

* and lots more...


## what sites do you extract from?
We only use openly visible sites. 

* https://europepmc.org is the flagship and the default in `getpapers`. There are millions of papers, mainly biomedical but a surprising number of maths, phys, materials, chemistry. 
* https://biorxiv.org Daily preprints in bio. @petermr has developed a scraper but it needs refining
* https://medrxiv.org As for bio, but medical. Uses same tech as bio.
* https://www.redalyc.org/ Latin America. @petermr in close contact with site and we may get a volunteer. 
* https://royalsociety.org who have made all their content openly accessible

also
* https://crossref.org metadata and search for all publications including closed. Will normally give URLs and abstracts (if available). No fulltext.
* https://doaj.org Directory of OA journals. Large dumps of metadata and text. Should use this more!

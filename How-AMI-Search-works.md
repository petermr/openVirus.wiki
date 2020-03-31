**Work In Progress! May not be consistent with the behaviour of the software!**

# Overall Data Flow

Given we have a valid CProject folder, with text or HTML versions of each item, `ami-search`can be used to analyse all the items and aggregate the results. The overall data flow is:

1. Make sure there is a `scholarly.html` . 
 If not, convert `fulltext.xml` to `scholarly.html` using `ami-transform` and a stylesheet (`nlm2html.xsl` , I think) .(uses a `make`-like strategy, i.e. only converts once)
1. sets up an empty `full.dataTables.html` based on `dataTables.js` . This is 6 years old:
```
  <link rel="stylesheet" type="text/css" href="http://ajax.aspnetcdn.com/ajax/jquery.dataTables/1.9.4/css/jquery.dataTables.css"/>
  <script src="http://ajax.aspnetcdn.com/ajax/jQuery/jquery-1.8.2.min.js" charset="UTF-8" type="text/javascript"> </script>
  <script src="http://ajax.aspnetcdn.com/ajax/jquery.dataTables/1.9.4/jquery.dataTables.min.js" charset="UTF-8" type="text/javascript"> </script>
``` 
1. extracts the bibliographic metadata from each `fulltext.html` into (a) col1: links to sources and full text (b) col2: abbreviated bibliograph for title and abstract. NEEDS: decent mousoever and readable display
1. reads the list of dictionaries (`--dictionary` option). NEEDS to check existence of dictionary.
1. iterate over `fulltext.html` with each dictionary. capture each hit as "word in context" snippet. Context is "pre", "exact" (match), "post". These are limited in length to 200 chars due to opposition from publishers. A hit has enough information to locate it in the document since absolute coordinates are fragile (see W3C annotation spec). Snippets are XML and listed in files named `results/search/<dictionaryName>/results.xml or empty.xml` . The `empty.xml` means no results (to make it easier to search without reading XML, Ugly).
1. calculate word frequencies independently of dictionaries. `ami-search` reads stopword files for (a) Common EN words, (b) Common 
1. Read snippets XML and generate frequencies/counts XML etc. per item. These are (
1. Read per-item XML data and generate top-level/summary XML or CSV (latter for co-occurrence data).
1. Generate HTML versions of XML and CSV for use.

# Example

...TBA...

# Implementation Details
 
...Rough statement of how the process is implemented, where it has scaling/performance consequences?...
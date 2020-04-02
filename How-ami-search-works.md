**Work In Progress!**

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
1. iterate over `fulltext.html` with each dictionary. capture each hit as "word in context" snippet. Context is "pre", "exact" (match), "post". These are limited in length to 200 chars. A hit with `pre` and `post` has enough information to locate it in the document since absolute coordinates are fragile (see W3C annotation spec). Snippets are XML and listed in files named `results/search/<dictionaryName>/results.xml or empty.xml` . The `empty.xml` means no results (to make it easier to search without reading XML, Ugly).
1. calculate word frequencies independently of dictionaries. `ami-search` reads stopword files for (a) Common EN words, (b) Common words in scholarly discourse (e.g. "journal", "method"...) and omits these. Words are split at whitespace. Stemming is applied (not sure how) and repeat words are stored in caches (Bloom Filters - I think I implemented  them).
1. Read snippets XML and generate frequencies/counts XML etc. per item. These are (a) copied to the appropriate cell of the `dataTables.html` with a frequecy cut off. NEED much better display with mouseover, histograms or other icons, links back to fulltext.
1. Read per-item XML data and generate top-level/summary XML or CSV (latter for co-occurrence data). These data are direct children of `CProject`. This is messy and there should probably be a `__summary` directory child of `CProject`. Note. The only children of `CProject` should be either `<CTree>`s or `__*` . If we redesigned it would be better to have the `CTree`s in a `__ctrees` directory but 5 years ago we didn't know where we'd be.
1. Generate HTML versions of XML and CSV for use. 

# Example

see https://github.com/petermr/openVirus/tree/master/examples/n95 

# Implementation Details
 
...Rough statement of how the process is implemented, where it has scaling/performance consequences?...

See https://github.com/petermr/ami3/blob/235cf550111d8bdaa5d8e50d6f1e8c0142bd9f35/src/main/java/org/contentmine/ami/tools/AbstractAMISearchTool.java#L208-L212

Implemented in Java, `AMISearchTool` , BUT, unfortunately, uses an old pre-picocli commandline for message-passing. This needs to be rewritten but it works. Scaling: There may be memory leaks for thousands of files (I think we create a `CTreeList` of the hits and this is not completely flushed` . Otherwise should be O(n) for times and O(1) for space.


## interpreting output
(more later)

**Work In Progress! May not be consistent with the behaviour of the software!**

# Overall Data Flow

Given we have a valid CProject folder, with text or HTML versions of each item, `ami-search`can be used to analyse all the items and aggregate the results. The overall data flow is:

1. Make sure there is a `scholarly.html` . 
a. If not, convert `fulltext.xml` to `scholarly.html` (uses a `make`-like strategy, i.e. only converts once) 
1. Scan text and generate snippets XML per item.
1. Read snippets XML and generate frequencies/counts XML etc. per item.
1. Read per-item XML data and generate top-level/summary XML or CSV (latter for co-occurrence data).
1. Generate HTML versions of XML and CSV for use.

# Example

...TBA...

# Implementation Details
 
...Rough statement of how the process is implemented, where it has scaling/performance consequences?...
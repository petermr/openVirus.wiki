From Andy Jackson:

```
I'm trying to understand the data flow of ami-search @Peter Murray-Rust -- am I right in thinking it goes:
Scan text and generate snippets XML per item.
Read snippets XML and generate frequencies/counts XML etc. per item.
Read per-item XML data and generate top-level/summary XML or CSV (latter for co-occurrence data).
Generate HTML versions of XML and CSV for use.
In particular, am I right in thinking that all the outputs are generated from the snippets?
```

`ami-search` processes a `CProject` and iterates over each `CTree`. 

* It creates `scholarly.html`. Probaly from ` "pseudo-make" where it skips 
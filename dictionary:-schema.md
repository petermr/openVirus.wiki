# schema for dictionaries

# mandatory

## name
Label to present to humans. Often the same as `term`, but could be different for abbreviations, (e.g. term =`nipgr`, name = `National Institute for Plant Genome Research`)  

## term
Used for searching. Normally EN.

## term.<lang>
Language equivalent for term, e.g. `term.hi` for Hindi.

# SPARQL-derived

## wikidataID (wikidata)
Normally a Q-number

##wikidataLabel
Text (in EN)

##description
Text from Wikidata (or possibly) Wikipedia

##description.<lang>
possible equivalent description , e.f. `description.hi`

##wikipedia URL / page
Typical URL:
https://en.wikipedia.org/wiki/Zika_virus
gives
`wikipedia=Zika_virus`

# optional wikidata-derived
## Wikidata Properties
in triple:
```
?subject ?property ?predicate .
```
we report `property` . Suggest we report this as:
`Pddd_text`


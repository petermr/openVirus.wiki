# schema for dictionaries

# mandatory

## name
Label to present to humans. Often the same as `term`, but could be different for abbreviations, (e.g. term =`nipgr`, name = `National Institute for Plant Genome Research`)  

## foo

## term
Used for searching. Normally EN.

## term.lang
Language equivalent for term, e.g. `term.hi` for Hindi.

# SPARQL-derived

## wikidataID (wikidata)
Normally a Q-number

## wikidataLabel
Text (in EN)

## description
Text from Wikidata (or possibly) Wikipedia

## description.lang
possible equivalent description , e.f. `description.hi`

## wikipedia URL / page
Typical URL:
https://en.wikipedia.org/wiki/Zika_virus
gives
`wikipedia=Zika_virus`

# synonyms


# optional wikidata-derived
## Wikidata Properties
in triple:
```
?subject ?property ?predicate .
```
we report `property` . Suggest we report this as:
`Pddd_text`

subject: Zika virus (Q202864) 
property: P1542 has effect
object: (Q27043680)Zika virus infection

The machine needs:

```
Q202864 P1542 Q27043680
```
human wants:
```
Zika virus has effect Zika virus infection
```

field in dictionary might be:
```
term = "Zika virus"
name = "Zika virus"
wikidata = "Q202864"
p_1542_has_effect = "Q27043680"
p_1542_has_effect.en = "Zika virus infection"

## Wikidata Items
not sure if we need this...
would be
```
Q999999999 P31 Q88888888
```
`p31` `instance of`  very common.






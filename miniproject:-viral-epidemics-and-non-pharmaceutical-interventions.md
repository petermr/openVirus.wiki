# Do Non-pharmaceutical Interventions (NPIs) have effects on viral epidemic controls?

## Owner: 
Zeyang Charles Li

## Background
NPIs are actions, apart from getting vaccinated and taking medicine, that people and communities can take to help slow the spread of illnesses like pandemic influenza (flu). NPIs are also known as community mitigation strategies [1]. Common NPIs include face masks, social distancing, quarantine etc.

## Objective
This miniproject is set to find, in literature, whether the reported NPIs have an effect on controlling viral epidemics.

## Methodology 
* Conduct manual binary classifications on communal corpus `Epidemic50noCov` and create a spreadsheet 
* Create dictionary specific to this miniproject, starting from Wikidata/Wikipedia and build dictionary with `amidict`

          https://en.wikipedia.org/wiki/Non-pharmaceutical_interventions
* Re-run the query with project-specific dictionary and retrieve a new corpus of 950 papers with `amisearch` `getpapers`
* Section papers to extract paragraphs mostly related to NPIs

## Software
* `amidict` will be used for creating dictionaries

   `ami` installation failed due to objective errors. `SPARQL` is then opted. 

   Current step: merging multiple SPARQL queries

* `getpapers` for retrieving papers in new corpora

   `getpapers` paper retrieving failed due to proxy server.

   `getpapers` runs after proxy setting change, a reduced corpus (k=580) was created.

   Current step: Attempts of reducing corpus size/ work locally.

* `KNIME` for data flow
* `R` for data analyses and visualisation


***

## Reference(s)
[1] https://www.cdc.gov/nonpharmaceutical-interventions/index.html
# ami section

## purpose
To split a document in a `Ctree` into sections. Based on:
* text labels in document
* `@class` attributes

### prerequisite:
* `scholarly.html` (preferably from JATS)

### constraints
* difficult to exytract from PDF or many raw HTML files.

## syntax 
### simple
Uses default heuristics. 
```
 ami -p <cproject> section
```

## help
```
Description
===========
Splits XML files into sections using XPath.
Creates names from titles of sections (or 'elem<num>.xml' if cannot)
optionally writes HTML (slow) using specified stylesheet
examples:
    --sections ALL --html nlm2html
         //not sure this works    --sections ABSTRACT ACK_FUND --write false

    --forcemake --extract table fig --summary figure table         // this seems to create sections OK, use this?
Options
=======
      --boldsections      convert paras with bold first sentence/phrase into subsections.
                          e.g. <sec id='s2.1'><p><bold>Extraction of Oils.</bold>. more text...</p></sec>
                          =>  <sec id='s2.1'><sec id='s2.1.1'><title>Extraction of Oils.</title>. <p>more text...
                            </p></sec>

      --extract[=<extractList>...]
                          extract float elements to subdirectory,default table, fig, supplementary)
                            Default: [table, fig, supplementary]
  -h, --help              Show this help message and exit.
      --html=<xsltName>   convert sections to HTML using stylesheet (convention as in --transform). recommend:
                            nlm2html; if omitted defaults to no HTML currently 201909 very slow since XSLT seems to be
                            slow,  seems to be size related (references can take 1 sec)
      --sections[=<sectionTagList>...]
                          sections to extract (uses JATSSectionTagger)
                          if none, lists Tagger tags
                          ALL selects all tags in Tagger
                          AUTO creates hierchical tree based on JATS and heuristics (default)
                          ,
                            Default: [AUTO]
      --sectiontype=<sectionType>
                          Type of section (XML or HTML) default XML. Probably only used in development
                            Default: XML
      --summary=<summaryList>...
                          create summary files for sections
                            Default: []
  -V, --version           Print version information and exit.
      --write             write section files (may be customised later);
```

## output

```

├── [ 608]  PMC6808808
│   ├── [7.4K]  eupmc_result.json
│   ├── [7.4K]  fulltext.xml
│   ├── [ 14K]  scholarly.html
... [snipped]
│   ├── [ 160]  sections
│   │   ├── [ 128]  0_front
│   │   │   ├── [ 256]  0_journal-meta
│   │   │   │   ├── [ 113]  0_journal-id.xml
│   │   │   │   ├── [ 117]  1_journal-id.xml
│   │   │   │   ├── [ 102]  2_journal-id.xml
│   │   │   │   ├── [ 151]  3_journal-title-group.xml
│   │   │   │   ├── [  80]  4_issn.xml
│   │   │   │   └── [ 162]  5_publisher.xml
│   │   │   └── [ 736]  1_article-meta
│   │   │       ├── [  94]  0_article-id.xml
│   │   │       ├── [ 164]  10_pub-date.xml
│   │   │       ├── [ 144]  11_pub-date.xml
│   │   │       ├── [  60]  12_volume.xml
│   │   │       ├── [  64]  13_issue.xml
```

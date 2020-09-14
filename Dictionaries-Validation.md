# validation

This wikipage can be used for peer-review of the dictionaries in the run-up to the hackathon.

## general principles of validation

A project-pair (A and B) should review each other's dictionaries: Here are some criteria:
* do they use standard fields? and names?
* do they have provenance ? (how they were created)
* do they work in `ami search`?

the content.

* are there entries which should be removed?
* are there mis-labelled mislinked entries (e.g. wikidata links to scientific articles)
* are there syntax or encoding problems?
* are there multilingual entries?

## country 

### overview

#### purpose

#### scope (including limitations)

### peer-review

#### reviewer A


## disease 
## drugs
## funders
## viruses
## test and trace
## zoonoses
## non-pharmaceutical interventions


# XSD schema generation

## online tools
There are several. Here's https://www.freeformatter.com/xsd-generator.html. It takes a dictionary (we use `country.xml`) and analyzes what `element`s occur, in what context (e.g. children). Then it analyzes each element to see if it has attributes and what it their type.

Here's the result:
```
<xs:schema attributeFormDefault="unqualified" elementFormDefault="qualified" xmlns:xs="http://www.w3.org/2001/XMLSchema">
  <xs:element name="dictionary">
    <xs:complexType>
      <xs:sequence>
        <xs:element type="xs:string" name="desc"/>
        <xs:element name="entry" maxOccurs="unbounded" minOccurs="0">
          <xs:complexType>
            <xs:sequence>
              <xs:element type="xs:string" name="synonym" maxOccurs="unbounded" minOccurs="0"/>
            </xs:sequence>
            <xs:attribute type="xs:string" name="_p297_country" use="optional"/>
            <xs:attribute type="xs:string" name="description" use="optional"/>
            <xs:attribute type="xs:string" name="name" use="optional"/>
            <xs:attribute type="xs:string" name="term" use="optional"/>
            <xs:attribute type="xs:anyURI" name="wikidataURL" use="optional"/>
            <xs:attribute type="xs:string" name="wikipediaURL" use="optional"/>
          </xs:complexType>
        </xs:element>
      </xs:sequence>
      <xs:attribute type="xs:string" name="title"/>
    </xs:complexType>
  </xs:element>
</xs:schema>
```

This what the schema creator guesses are what the author intended but it needs editing. We will wish to make some attributes `required` and look at the `type` of `wikipediaURL`.

### Interpretation
*
```
<xs:schema attributeFormDefault="unqualified" elementFormDefault="qualified" xmlns:xs="http://www.w3.org/2001/XMLSchema">
```
The root element is `schema` (the rest set the namespaces).

*
```
  <xs:element name="dictionary">
```
This defines an element `dictionary` and
```
      <xs:attribute type="xs:string" name="title"/>
```
requires it to have an attribute `title`, so:
```
<dictionary title="foobar" > ... </dictionary>

* 

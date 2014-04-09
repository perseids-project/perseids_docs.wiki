## Overview
Annotations submitted and approved through Perseids which target a text or passage from a text available in Perseus should be accessible from the text display of that text and/or passage in Perseus.

Related perseids-dev elist mail threads:

https://elist.tufts.edu/wws/arc/perseids-dev/2013-12/msg00012.html

## Requirements
### Relevance Criteria
An annotation is considered relevant and available for viewing if:

Texts:

* it targets a specific passage of the displayed version of a text and that passage is fully encompassed within the displayed text passage (e.g. if displaying urn:cts:greekLit:tlg0012.tlg001.perseus-eng1:1.1-1.100 and the annotation targets urn:cts:greekLit:tlg0012.tlg001.perseus-eng1:1.1-1.10)
*it targets a specific passage of the displayed version of text and that passage starts within the displayed text passage (e.g. if displaying urn:cts:greekLit:tlg0012.tlg001.perseus-eng1:1.1-1.100 and the annotation targets urn:cts:greekLit:tlg0012.tlg001.perseus-eng1:1.99-1.105)
* it targets a specific passage of the _notional work_ of a text and that passage is fully encompassed within the displayed text passage (e.g. if displaying urn:cts:greekLit:tlg0012.tlg001.perseus-eng1:1.1-1.100 and the annotation targets urn:cts:greekLit:tlg0012.tlg001:1.1-1.10)
*it targets a specific passage of the _notional work_  of text and that passage starts within the displayed text passage (e.g. if displaying urn:cts:greekLit:tlg0012.tlg001.perseus-eng1:1.1-1.100 and the annotation targets urn:cts:greekLit:tlg0012.tlg001:1.99-1.105)
* it targets the specific displayed version of the text and does not specify any particular passage (e.g. if displaying urn:cts:greekLit:tlg0012.tlg001.perseus-eng1:1.1-1.100 and the annotation targets urn:cts:greekLit:tlg0012.tlg001.perseus-eng1)
* it targets the _notional work_ of the text and does not specify any particular passage (e.g. if displaying urn:cts:greekLit:tlg0012.tlg001.perseus-eng1:1.1-1.100 and the annotation targets urn:cts:greekLit:tlg0012.tlg001)

Artifacts:

* it targets the artifact being displayed
* it targets an image of the artifact being displayed

### Design
1. The accepted and published student annotations, serialized as OA XML/RDF, will be loaded into a triple store 
2. there will be a button on the full text and artifact displays to display/hide the annotations widget
3. upon page load the annotations widget will execute an ajax request to query the triple store for relevant annotations (see above criteria)
4. the annotations widget will display some sort of abbreviated preview of the annotations available for the selected passage, edition, text (or artifact). 
5. there will be controls to sort the results randomly or by date, author, etc. and to link to a full display of all the available annotations in a new page (i.e. so as not to have to do everything in the widget)
6. for annotations targeting texts, if there are multiple annotations at different levels (e.g. one that targets the passage, another the work as a whole, etc). these will be presented in separate lists

### P4 Changes required:
* include annotations javascript library on text and artifact displays
* add hopper.properties setting for location of sparql endpoint
* add meta tag to text and artifact display headers with location of sparql endpoint
* modify #cts-passage-uri to represent the citation range displayed not just the start citation
* add rdf-a to data-identifiers widget, using lawd ontology:

    `@prefix ns1: <http://lawd.info/ontology/> .`

    `@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .`

    `<http://data.perseus.org/citations/urn:cts:greekLit:tlg0019.tlg006.perseus-eng1:685-708> a ns1:Citation;`
        `ns1:represents <http://data.perseus.org/texts/urn:cts:greekLit:tlg0019.tlg006.perseus-eng1> .`
    
    `<http://data.perseus.org/texts/urn:cts:greekLit:tlg0019.tlg006> a ns1:ConceptualWork .`

    `<http://data.perseus.org/texts/urn:cts:greekLit:tlg0019.tlg006.perseus-eng1> a ns1:WrittenWork;`
        `ns1:embodies <http://data.perseus.org/texts/urn:cts:greekLit:tlg0019.tlg006>;`
        `rdfs:isDefinedBy <http://data.perseus.org/catalog/urn:cts:greekLit:tlg0013.tlg007.perseus-eng1> .`

    `<div id="data-contents" class="contents">`
        `<div id="cts-passage-uri"`
            `resource="http://data.perseus.org/citations/urn:cts:greekLit:tlg0019.tlg006.perseus-eng1:685-708"`
            `typeof="http://lawd.info/ontology/Citation">`
            `<span class="data-label">Citation URI:</span>`
            `<a href="http://data.perseus.org/citations/urn:cts:greekLit:tlg0019.tlg006.perseus-eng1:685-708"`
                `>http://data.perseus.org/citations/urn:cts:greekLit:tlg0019.tlg006.perseus-eng1:685-708</a>`
            `<div id="cts-work-uri" typeof="http://lawd.info/ontology/WrittenWork"`
                `resource="http://data.perseus.org/texts/urn:cts:greekLit:tlg0019.tlg006.perseus-eng1"`
                `property="http://lawd.info/ontology/represents">`
                `<span class="data-label">Work URI:</span>`
                `<a href="http://data.perseus.org/texts/urn:cts:greekLit:tlg0019.tlg006"`
                    `>http://data.perseus.org/texts/urn:cts:greekLit:tlg0019.tlg006</a>`
                `<div id="cts-text-uri" typeof="http://lawd.info/ontology/ConceptualWork"`
                    `resource="http://data.perseus.org/texts/urn:cts:greekLit:tlg0019.tlg006"`
                    `property="http://lawd.info/ontology/embodies">`
                    `<span class="data-label">Text URI:</span>`
                    `<a href="http://data.perseus.org/texts/urn:cts:greekLit:tlg0019.tlg006"`
                        `>http://data.perseus.org/texts/urn:cts:greekLit:tlg0019.tlg006</a>`
                `</div>`
                `<div id="cts-catalog-uri" `
                    `resource="http://data.perseus.org/catalog/urn:cts:greekLit:tlg0013.tlg007.perseus-eng1" `
                    `property="http://www.w3.org/2000/01/rdf-schema#isDefinedBy">`
                    `<span class="data-label">Catalog Record URI:</span>`
                    `<a target="_blank"`
                        `href="http://data.perseus.org/catalog/urn:cts:greekLit:tlg0013.tlg007.perseus-eng1"`
                    `>http://data.perseus.org/catalog/urn:cts:greekLit:tlg0013.tlg007.perseus-eng1</a>`
                `</div>            `
            `</div>`
        `</div>`
    `</div>`


* add object uri to Artifact display

### Linked Data Config (data.perseus.org) changes required
* decide on uris for published student annotations and configure

### Annotation data items
* decide on uris for published annotations and update data in git
* add student names and update data in git

### Fuseki deployment
* make sure startup script is in init.d 
* add to Perseus IT Inventory
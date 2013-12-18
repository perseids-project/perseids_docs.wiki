## Proposed Functionality
We will add support for CITE URNs as identifiers, and CITE Collection Services for working with
data objects identified via CITE URNs.

## Design Overview
* Create base cite_identifier model class.
* Extend this class with different functionality per document type
    * Commentary collection items as OAC annotations with a single inline body element containing ContentAsText
    * Treebank collection items as Treebank XML documents
* Create a cite library for common CITE urn operations and interaction with CITE collection inventories, supported by the Java cite.jar from the HMT project 
* Add controller support for 
    * creating a new collection item by linking into SoSOL with a CITE urn identifying the collection (i.e. no object component)
    * creating a new version of a collection item by linking into SoSOL with a CITE urn identifying the object
        * should support with or without version - if no version supplied, then use the latest version

### Open Questions
* should the SoSOL application itself provide a CITE Collection Service API to disseminate collection items from the master repo, or should we provide a dissemination of collection items to a receiving collection service?
* should the SoSOL application itself supply an interface for browsing available collections?
* should the create functionality be implemented through the data management api?

### Limitations/Extensions to CITE support
* CITE collection items managed by SoSOL are for now limited to items containing only 2 properties: a citeurn property and a string property for the contents of the object.
* I've added an extension to the CITE schema: the addition of an x-perseidsmax attribute on CITE object property defines max length of a text field 
    * as currently implemented this is a bit of a hack - SoSOL code assumes only one restricted field per collection so that it can not need to worry about which object property to look at in the CITE inventory

## Status
Basic support for creating new collection object implemented. Still to do:
* CITE Object validation 
* creating new version of a collection object
* include documentation on CITE Identifiers in SoSOL codebase

**Open Issues:** https://github.com/sosol/sosol/issues?labels=CITE+Identifiers&page=1&state=open
Plus search SoSOL code for #TODO markers

## Design Notes
* Change uri for inline content to use # instead of / - then have citekit interpret e.g. http://data.perseus.org/urn:cite:perseus:xxx.xx.x#commentary as a request for the commentary property of a cite object ?


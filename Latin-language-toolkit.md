## Perseids Workflows
* preparation of text for morpho-syntactic annotation 
    * template creation
    * pre-parse
* board review of submitted morpho-syntactic annotation
* user check of in-progress annotation
* feedback of manual curation data to related service 
* maintance/update of lexical entity inventory
* dynamic syllabus - search/filter of sentences by selected criteria

## Integration points
### LLT
* segmentation
* tokenization 
* full syntactic parse
* clause identification
* corrections from parser (both alpheios editor and perseids/sosol as clients)
* corrections to parser

Possible inputs:
* single phrase or sentence
* document (supported formats?)
    * specified by URI
    * text supplied 
* corrected parse
* Options..?

Possible outputs:

### Perseids
* Annotation and/or Morphology Service (LLT as remote "repository" or engine?)
    * or BSP cache and notification service (service to LLT) ?
* SoSOL Service Manager (client to LLT)
* Alpheios Editors (client to LLT)
* Alpheios plugins (client to LLT)

## Questions and Discussion Points
* ability for X509 certificate exchange with bsp? (for direct deposit of results to cache service)
*  options for parsing?
    * pre-tokenized?
    * tokenized by llt
* lexical entity uris?
* latin lexical entity inventory 
* visualization of parser decision tree? (can we model this in the alpheios editor??)
* what if anything is currently viable as a runtime call?
* Annotation Service API 
* Morphology Service API
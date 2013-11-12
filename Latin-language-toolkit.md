## Integration points

### LLT
* segmentation
* tokenization 
* full syntactic parse
* clause identification
* automatic correction (both alpheios editor and perseids/sosol as clients)

Possible inputs:
* single phrase or sentence
* document (supported formats?)
    * specified by URI
    * text supplied 
* Options..?

Possible outputs:

### Perseids
* Annotation Service (proxy to LLT)
* SoSOL Service Manager (client to LLT)
* BSP cache and notification service (service to LLT)
* Alpheios Editors (client to LLT)
* Alpheios plugins (client to LLT)

## Questions and Discussion Points
* ability for X509 certificate exchange with bsp? (for direct deposit of results to cache service)
*  options for parsing?
    * pre-tokenized?
    * tokenized by llt
* lexical entity uris?
* latin lexical entity inventory 
* visualization of parser decision tree?
* what if anything is currently viable as a runtime call?
* Annotation Service API 
* Morphology Service API
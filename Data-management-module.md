## Proposed Functionality
The Data Management Module will provide the ability to import resources from external sources for annotation. This module will support use of the CTS and CITE APIs for retrieval of annotation targets as well as simple HTTP GET requests. In addition, the module will expose an import API that external applications can use to POST data back to SoSOL, and an export API that responds to GET requests for resources managed by SoSOL

Note that in addition to providing the ability to import new annotation targets, this module will also enable the import/upload of existing OAC-compliant annotations for refinement and correction. The Pelagios dataset is one example of a dataset that SoSOL can be used to curate in this way. In theory, annotations made under Shared Canvas implementations would also be compatible, although this will depend upon how the annotation targets and the underlying graph are preserved. 

## Design Overview
* RESTful API responding to standard HTTP method types:
    * POST or PUT => create/import item
    * PATCH => update item
    * GET => retrieve item
* standards to consider:
    * AtomPub 
    * HAL
    * OData
    * xml-patch http://tools.ietf.org/html/rfc5261  
    * json-patch http://tools.ietf.org/html/draft-ietf-appsawg-json-patch
* AuthN/Z
    * should be implemented by making SoSOL an OAuth2 provider - s/b existing libraries available 
* sample requests
    * `/dmm_api/item`
        * returns list of available item identifier 
    * `/dmm_api/item/<item_type>`
        * returns list of available items
    * `/dmm_api/item/<item_type>/<id>`
        * returns requested item
    * `/dmm_api/item/<item_type>/<id>/partial?q=`
        * returns partial item ( as specified by the query in the q parameter)
    * `/dmm_api/item/<item_type>/<id>/info`
         * returns informational metadata about an item but not the item itself
    * `/dmm_api/publication`
        * returns list of available publications??
* DMM API controller calls appropriate model object per item type

### Open Questions
* do we want the API to work on publications as well as individual items?
* what is appropriate access control for the API requests?

## Status

* Preliminary implementation in perseus_shibboleth branch of SoSOL in controllers/dmm_api_controller.rb
    * Supports GET and POST requests
    * using POST for PATCH until we can upgrade to Ruby 4
    * OAuth support not yet implemented - for now it uses the csrftoken cookie to share the session and assumes the calling app is on the same domain. 
        * CSRF token retrieval requires an authentication session to retrieve, and is set to timeout 60 minutes after last request


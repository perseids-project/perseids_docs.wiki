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
    * `/dmm_api/item/create/<item_type>`
        * returns newly created item id
    * `/dmm_api/item/<item_type>/<id>`
        * returns requested item
    * `/dmm_api/item/<item_type>/<id>/partial?q=`
        * returns partial item ( as specified by the query in the q parameter)
    * `/dmm_api/item/<item_type>/<id>/append`
        * append a partial item
    * `/dmm_api/item/<item_type>/<id>/info`
        * returns informational metadata about an item but not the item itself
    * `/dmm_api/item/<item_type>/<id>/return/<action>`
        * re-entry url from an external edit session
    * `/dmm_api/publication`
        * returns list of available publications??
    * `/dmm_api/item/<item_type>/<id>/comments`
        * returns a JSON array of comment objects adhering to the following format:
        `{"comment_id":"<id>", "reason":"<reason>", "user":"<commenter name>","created_at":"<create date>","updated_at","<update date>", "comment":"comment text">}`
    * `/dmm_api/item/<item_type>/<id>/comments?q=<reason>`
        * filters the comments response by the specified reason text
        * Valid 'reason' values are currently 'general' and 'review'
    * POST to `/dmm_api/item/<item_type>/<id>/comments`
        * with the body set to 
        `{"reason":"<reason>", "comment":"comment text">}`
         creates a new comment on the supplied identifier (all other fields supplied in input will be ignored)
    * POST `/dmm_api/item/<item_type>/<id>/comments`
        * with the body set to 
        `{"comment_id":"<comment_id>", "reason":"<reason>", "comment":"comment text">}`
        updates the comment text of the supplied comment_id (all other fields supplied in input will be ignored)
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

### Sample Integration using CSRF token

#### SoSOL Integration Points

1. Tool edit/view urls are defined in the [tools.yml](https://github.com/sosol/sosol/blob/perseus_shibboleth/config/tools.yml) configuration file
1. The Model controller provides to the Edit View link(s) to edit the specific instance of the model in the external tool
    * For the Treebank Editor integration, the [TreebankCiteIdentifier](https://github.com/sosol/sosol/blob/perseus_shibboleth/app/models/treebank_cite_identifier.rb) model class transforms the treebank XML document via XSLT to a list which links each sentence in the file to the Alpheios Editor
1. The Model Edit view presents the links to the end user

#### Tool Integration Points

1. The Tool is deployed on the same domain as SoSOL and is configured with the following SoSOL DMM_API urls:
    * INFO `/dmm_api/item/<item_type>/<id>/info`
    * GET/PUT/PATCH for item `/dmm_api/item/<item_type>/<id>` AND/OR
    * GET/PUT/PATCH for _partial_ item `/dmm_api/item/<item_type>/<id>/partial?q=`
    * REENTRY `/dmm_api/item/<item_type>/<id>/return/<action>`
1. The Tool is also configured with the name of the cookie and HTTP header used to share the CSRF token

In the case of the [Alpheios Treebank Editor](http://alpheios.net/content/installation-alpheios-treebank-editor), this is all implemented via `<meta/>` tags on the application's [entry page](http://sourceforge.net/p/alpheios/code/HEAD/tree/utilities/treebank-editor/trunk/treebank-editsentence-perseids.xhtml):

`<meta name="alpheios-getInfoURL" content="http://sosol.perseids.org/sosol/dmm_api/item/TreebankCite/DOC_REPLACE/info"/>`
`<meta name="alpheios-getSentenceURL" content="http://sosol.perseids.org/sosol/dmm_api/item/TreebankCite/DOC_REPLACE/partial?q=s%3DS_REPLACE"/>`
`<meta name="alpheios-putSentenceURL" content="http://sosol.perseids.org/sosol/dmm_api/item/TreebankCite/DOC_REPLACE/partial?q=s%3DS_REPLACE"/>`
`<meta name="alpheios-exitURL" content="http://sosol.perseids.org/sosol/dmm_api/item/TreebankCite/DOC_REPLACE/return/edit"/>`
`<meta name="alpheios-sessionTokenName" content="csrftoken"/>`
`<meta name="alpheios-sessionHeaderName" content="X-CSRF-Token"/>`

Placeholders are used for the specific item identifiers and query in the API urls. These are supplied to the Alpheios Editor in the sentence-specific URLs constructed for the SoSOL view. (For the SoSOL integration DOC_REPLACE = the SoSOL item id and S_REPLACE = the partial item query string).

The Alpheios code understands the doc parameter in its input to be the replacement value for the DOC_REPLACE and the s parameter to be the replacement value for the S_REPLACE placeholder.

So, an example link from the SoSOL application to the Alpheios editor looks like:
`http://sosol.perseids.org/alpheios/app/treebank-editsentence-perseids.xhtml?doc=1500&s=5&numSentences=50`

See also [Alpheios-integration](Alpheios-integration)
## Proposed Functionality
Management of complex annotation bodies through type-specific editors. The additional annotation types we are considering in scope for this proposal 
* morpho-syntactic annotations that adhere to the Perseus Ancient Latin and Greek Treebank schema and that can be edited using the Alpheios Treebank Editor
* translation alignment annotations that adhere to the Alpheios Text Alignment schema and that can be edited using the Alpheios Alignment Editor

By the end of the grant period it will be possible for a user to specify one or more target text passages from the corpus covered by the Perseus Ancient Greek and Latin treebanks and build up a dynamic syllabus from those target passages which includes: (a) vocabulary lists (b) inflection and grammatical constructions (c) passages from other texts in the corpus which can be used to quiz students on vocabulary and grammar (d) sentences for morpho-syntactic annotation assignments (e) passages for translation and translation alignment assignments. Students will be able to create, edit and store their annotations in SoSOL and instructors will be able to review and approve (or reject) those annotations in SoSOL (in both cases leveraging the Alpheios editors as annotation interfaces).

## Design Overview

### Alpheios Editors
* use the SoSOL [Data Management Module API](Data-management-module) to get and retrieve data from the SoSOL platform.
* Enable Session/cross-origin resource sharing per the DMM API design
    * initially SoSOL will share only on the same origin using by setting a csrf session token in a cookie and receiving it in posts in X-CSRF-Token HTTP header.
    * goal is to support cross-origin requests using OAUTH2 
* Enable support for more RESTful urls for get/put/info requests to the server. 
  
## Status
* basic Treebank Editor integration complete (limited to deployment on same domain as SoSOL). Includes the following changes to the treebank editor code:
    * Session sharing: allow the name of the cookie and header to be set in metadata and to retrieve the cookie/set the header for POST requests
        * See diff http://sourceforge.net/p/alpheios/code/4252/tree//utilities/trunk/alph-edit-utils.js?diff=517e939534309d2f050e2faf:4251
    *  RESTful URL: using placeholders for the parameter values rather than assuming they are supplied in fixed parameter names in the query string.
        * See diff http://sourceforge.net/p/alpheios/code/4251/tree//utilities/treebank-editor/trunk/treebank-editsentence.xhtml?diff=517e939534309d2f050e2faf:4250

See also [ULEI Fall 2013 Treebanking](http://sites.tufts.edu/perseids/workflows/treebanking-workflows/)
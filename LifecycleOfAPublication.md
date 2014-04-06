# Lifecycle of a Publication

PerseusDL/canonical

==> manual [ to do, should be forks of a common repo ]

Perseids git canonical repo

==> Editable Pieces

CTS Epidoc Edition
--CTS Epidoc Translation*  [ to do, Translation should be possible at top level ]
--CTS TextInventory [ to do, enable editing of the inventories themselves, and commit should update ]
-CITE Treebank Annotation
-CITE Alignment Annotation
-CITE Commentary Annotation
TODO:
-CITE Object general
--OA Annotation [ to do, editing annotations should be possible at hte top level ]

CTS texts available for edit controlled by CTS TextInventory
May have multiple text inventories
SoSOL config ties inventory name to identifier type
eXist Alpheios CTS used to provide CTS API functionality

==> Internal Editors
Each document (identifier model) type has an internal xml editor
IMGSPECT is a jQuery plugin module integrated into the internal xml editor

Commentary Markdown editor (via pagedown library)

==> External Editors (Tools)

OA Annotation Editor [ Apache deployment HTML+JS+XSLT only]
Alignment Editor [ eXist deployment HTML + JS + XSLT + XQUERY ]
Treebank Editor [ eXist deployment HTML + JS + XSLT + XQUERY ]

Above 3 
- use SoSOL RESTful API to get/put partial updates to files
- session sharing via CSRF cookie (Deployed on same domain but not absolutely required)

Toponymn Editor (Pelagios/Recogito)
- uses SoSOL RESTful API to put partial updates to files
- one way only -- sends URI to Recogito to retrieve text for annotation
- pulls annotations from Recogito



==> External Services
CTS
Tokenizer [ LLT and Perseids ]
todo:
Annotation Service?
Named Entity Recogition?
Text Reuse ??


==> Validation and Transformation


==> Review/Approval

==> Dissemination

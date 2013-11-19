## Feedback from 2013-11 Treebanking Workshop
* Realtime Logic-based validation of user-input while annotating 
* Realtime validation against a pre-selected goldstandard while annotating
* Ability to edit using multiple tag sets at once, saving multiple annotations 
* During review have ability to automatically compare against one or more selected gold standards 
* Ability to use a parser to automatically correct a complete or partial annotation
* Ability to annotate and correct anaphora
* Better handling of ellipses
    * ability to supply the elided form while annotating
    * ability to use a uri to point at the implied reference
* Support for cross-sentence linking
    * The ability to tag so as to link sentences back and forth with one another will allow for analyses of rhetorical figures (ellipsis and anaphora being the first), and eventually to stylistic and literary analysis. 
* Pedagogical/research focused annotation tags
* Ability to support multiple layers and types of annotation (e.g. while doing morpho-syntactic annotation, ability to annotate named entities, semantic meaning, etc.)
* Ability to display short definition, translation, morphemes in annotation interface
* Ability to use automated methods to identify sentences for annotation based upon various criteria
* Improvements to tokenization procedures (e.g. for Latin, automatic split of enclytics)
* Support for nested tag sets
* Support for automated linking to various grammars while annotating
* Use of frequency data or other means to improve automatic morphological analysis during template creation.
* Ability automatically renumber elements in the tb.xml file (e.g. after splitting/joining words and sentences)
* Intelligent versioning/review process whereby the changes can be filtered by the type of change
    * e.g. the process would identify places where we changed tokens (and / or word ids) while ignoring changes to things like pos and head, and vice-versa. This will help not only in reviewing but also in ultimate re-syncing of the annotations with the underlying source text
* display urn/url identifier for sentence in edit and list displays 

## Alignment Editor Desiderata (2013-11-19 Discussion with Stella, Maryam, Frederik - ULEI)
* Support rtl text for languages other than arabic
* Ability to see related annotations (e.g. treebanking) and alignments (e.g. see french while working on English) while aligning
* Ability to search texts by criteria (e.g. which use lemma X) and select for alignment
* support for character-based alignment (e.g. align only endings)
* increased (or no) limits on number of words which can be aligned at one time
* ability to customize segmentation approach for alignment (e.g. sentences are not always the right chunk)
* Ability to compare against different gold-standards (e.g. maximally vs minimally aligned, etc.)
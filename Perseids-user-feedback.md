## Feedback from 2013-11 Treebanking Workshop
* [Realtime Logic-based validation of user-input while annotating](https://github.com/PerseusDL/perseids_docs/issues/36)
* [Realtime validation against a pre-selected goldstandard while annotating](https://github.com/PerseusDL/perseids_docs/issues/37)
* [Ability to edit using multiple tag sets at once, saving multiple annotations](https://github.com/PerseusDL/perseids_docs/issues/38) 
* [During review have ability to automatically compare against one or more selected gold standards](https://github.com/PerseusDL/perseids_docs/issues/39)
* [Ability to use a parser to automatically correct a complete or partial annotation](https://github.com/PerseusDL/perseids_docs/issues/36)
* [Ability to annotate and correct anaphora](https://github.com/PerseusDL/perseids_docs/issues/40)
* [Better handling of ellipses](https://github.com/PerseusDL/perseids_docs/issues/41)
    * [Alpheios Editor bug](https://github.com/PerseusDL/perseids_docs/issues/53) https://elist.tufts.edu/wws/arc/perseids-dev/2014-01/msg00007.html
    * ability to supply the elided form while annotating
    * ability to use a uri to point at the implied reference
* [Support for cross-sentence linking](https://github.com/PerseusDL/perseids_docs/issues/42)
    * The ability to tag so as to link sentences back and forth with one another will allow for analyses of rhetorical figures (ellipsis and anaphora being the first), and eventually to stylistic and literary analysis. 
* Pedagogical/research focused annotation tags
* [Ability to support multiple layers and types of annotation](https://github.com/PerseusDL/perseids_docs/issues/43) (e.g. while doing morpho-syntactic annotation, ability to annotate named entities, semantic meaning, etc.)
* [Ability to display short definition, translation, morphemes in annotation interface](https://github.com/PerseusDL/perseids_docs/issues/44)
* [Ability to use automated methods to identify sentences for annotation based upon various criteria](https://github.com/PerseusDL/perseids_docs/wiki/Requirements-for-Annotation-Template-Creation)
* [Improvements to tokenization procedures (e.g. for Latin, automatic split of enclytics)](https://github.com/PerseusDL/perseids_docs/wiki/Requirements-for-Annotation-Template-Creation)
* [Support for nested tag sets](https://github.com/PerseusDL/perseids_docs/issues/46)
* [Support for automated linking to various grammars while annotating](https://github.com/PerseusDL/perseids_docs/issues/44)
* [Use of frequency data or other means to improve automatic morphological analysis during template creation.](https://github.com/PerseusDL/perseids_docs/wiki/Requirements-for-Annotation-Template-Creation)
* Ability automatically renumber elements in the tb.xml file (e.g. after splitting/joining words and sentences) [ Implemented via https://github.com/sosol/sosol/blob/perseus_shibboleth/data/xslt/cite/treebankrenumber.xsl ]
* [Intelligent versioning/review process whereby the changes can be filtered by the type of change](https://github.com/PerseusDL/perseids_docs/issues/48)
    * e.g. the process would identify places where we changed tokens (and / or word ids) while ignoring changes to things like pos and head, and vice-versa. This will help not only in reviewing but also in ultimate re-syncing of the annotations with the underlying source text
* display urn/url identifier for sentence in edit and list displays (Implemented)

## Alignment Editor Desiderata (2013-11-19 Discussion with Stella, Maryam, Frederik - ULEI)
* [Support rtl text for languages other than arabic](https://github.com/PerseusDL/perseids_docs/issues/49)
* [Ability to see related annotations (e.g. treebanking) and alignments](https://github.com/PerseusDL/perseids_docs/issues/44) (e.g. see french while working on English) while aligning
* [Ability to search texts by criteria (e.g. which use lemma X) and select for alignment](Requirements for Annotation Template Creation)
* [support for character-based alignment (e.g. align only endings)](https://github.com/PerseusDL/perseids_docs/issues/50)
* [increased (or no) limits on number of words which can be aligned at one time](https://github.com/PerseusDL/perseids_docs/issues/51)
* [ability to customize segmentation approach for alignment (e.g. sentences are not always the right chunk)](https://github.com/PerseusDL/perseids_docs/wiki/Requirements-for-Annotation-Template-Creation)
* [Ability to compare against different gold-standards (e.g. maximally vs minimally aligned, etc.)](https://github.com/PerseusDL/perseids_docs/issues/39)

## Feedback from Tufts Fall Myth Class - Commentary Annotation Feature
* [Improvements to word count limits: display current word count on editing screen and in error message. Verify that word count is correct (seems to be different from ms word, eg.)](https://github.com/PerseusDL/perseids_docs/issues/72)
* [Submission screen not user friendly: difficult to figure out how to submit](https://github.com/PerseusDL/perseids_docs/issues/73)
* [Review enhancement: would to be able to be able to add comments directly in essays](https://github.com/PerseusDL/perseids_docs/issues/62)
* [Edit interface: insufficient formatting options - e.g. would like to be able to have paragraph distinctions](https://github.com/PerseusDL/perseids_docs/issues/63)
* Review Comments: most students read review comments in the email rather than in the SoSOL interface and email formatting was not very good.  
* Successful use on use tablets, phones, ipods
* Notifications: should be configured to send a notification to owner upon submission (just a board configuration change)
* [Review workflow: need a way to identify in the system when a board member is current voting on an identifier so that comments aren't duplicated (e.g in a board where 1 vote = accept or reject)](https://github.com/PerseusDL/perseids_docs/issues/74)
* [Review workflow: once a  review cycle is initiated subsequent submissions should be directed to the original reviewer (with ability to override or pass to other reviewer if necessary)](https://github.com/PerseusDL/perseids_docs/issues/64)
* Account setup: Use of nicknames on accounts difficult for reviewers
* [Review workflow: would be nice to have the ability to limit # of times to submit for revision](https://github.com/PerseusDL/perseids_docs/issues/66)
* Statistics/Events: need [interface to query statistics](https://github.com/PerseusDL/perseids_docs/issues/67) and [additional event recording (e.g. record event for rejection)](https://github.com/PerseusDL/perseids_docs/issues/75)
* [Should support separate bibliography feature for commentaries](https://github.com/PerseusDL/perseids_docs/issues/68) (so doesn't get included in word count)
* [Links to commentary targets in editing interface need to work](https://github.com/PerseusDL/perseids_docs/issues/69)
* [Notifications: should have ability to send reminders to users with work in progress that hasn't been submitted](https://github.com/PerseusDL/perseids_docs/issues/70)

## Feedback from Tufts Fall Myth Class - Dynamic Syllabus Prototype 
* [Mixed SSL/Non-SSL Content not handled well by all browsers (display of non-SSL perseus content - i.e. the AA data - in iframe of an SSL site needs a different solution (or SSL-enabled Perseus)](https://github.com/PerseusDL/perseids_docs/issues/71)
* Difficult to read longer passages within the interactive syllabus, preferred to read them in Perseus 
* Artifact display needs improvement - might be better to just bring them to Perseus or show the thumbnails for all images for the artifact ( sometimes it is unclear how many images are connected, sometimes hard to see the object in its entirety, sometimes didn't write the essay because they couldn't see the image at all - SSL problem)
* Successful use on use tablets, phones, ipods
* Pre-publication interface wasn't sufficient - wasn't clear what it was, how to access, etc. (Generally concept of 'publication' wasn't well understood - would have been better if demonstrated in advance)



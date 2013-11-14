## Overview of Proposed Functionality and Supported Workflows

### In Scope
Integration with the [Latin Language Toolkit](http://christof.github.io/llt/) will directly enable us to support the following in-scope workflows identified in the original proposal:

* Automatic creation of annotation templates and population of annotation data for
supported annotation types using analytical services.
    * Related LLT APIs:
        * Segmentation  
        * Tokenization
        * Parse
* Support for more configurable options for tokenization and segmentation of input TEI texts 
    * Related LLT APIs:
        * Segmentation  
        * Tokenization
* Feedback of manual curation data to related service 
    * Related LLT APIs:
        * Correction/Categorization?
* Dynamic Syllabus: ability to search a corpus for passages meeting user-supplied thresholds for matching/non-matching vocabulary and grammar
    * Use of full texts (Latin) parsed by LLT
* Dynamic Syllabus: identification of common grammatical constructions from morpho-syntactic annotations
    * Use full texts (Latin) parsed by LLT

### Out of Scope

The following additional workflows, which aren't currently supported by either LLT or Perseids, but which are in long-term plans for each and could be considered for future work, given additional support, include:

1. Use of analytical services to expedite review process for morpho-syntactic annotation
1. Real-time responsive automated user feedback during annotation (e.g. user chooses something the rule-based parser logic knows is impossible)
1. Visualizations of parser logic/decision trees for pedagogical purposes
1. Creation of machine-actionable curation/provenance data tracking complex interactions between annotators, editors and parsers in the annotate/review/correct/submit workflows
* Expanded use cases for dynamic syllabus related to:
    * search/filter/selection based on grammatical construction
    * pre-identification of clauses for annotation
    * submission of complete trees for automated parser correction (i.e. where no gold-standard exists)
* Layered Annotations of Anaphora, Ellipses, Cross-Sentence Linkages, etc.

## Implementation Plan
* We will deploy the LLT services on the Perseids server designated for supporting services (i.e. services.perseids.org)
    * Tokenization, Segmentation Services will be provided by LLT as WAR files which can be deployed under Tomcat and use a Postgresql database (negligible disk space required)
    * Parse, correction service deployment requirements still TBD
* All LLT Services will accept URIs which can be resolved to plain text 
* Perseids/SoSOL workflow will use BSP Cache Service to manage workflows which involve calls to multiple LLT services 
* Perseus Linked Data Services will support text format URIs for all text to be parsed by the LLT
* Annotation Service API will be extended to produce text based templates parsed from various types of TEI markup (e.g. including support for customized handling of app crit elements, etc.)
* Annotation Service change required to enable pre-tokenized and segmented text as input
* Morphology Service change required enable pre-tokenized text as input
* SoSOL review workflow changes required to 
    * support service calls upon review and option to "accept" but return for additional processing
    * support service calls upon finalization
* SoSOL community review board fixes required
* Alpheios editor changes required to support categorization of corrections (LLT team to provide categorization vocabulary for their parser)
* Latin Lexical Entity inventory will be started from combination of Perseus and LLT data and used to enable lexical entity URIs in morphology service output for Latin

## Workflow Details

### Curation of Pre-parsed texts
1. We will use the LLT to pre-parse a handle of Latin texts (exact texts TBD, will be mostly Caesar but should try at least one other author) and put the results in to the Perseids git repository of treebanks available for curation

### Classroom Annotation Workflow
1. Professor creates syllabus including any of the following morpho-syntactic annotation targets
    * passages from Perseus 
    * professor-supplied sentences
    * student-supplied sentences
1. Student starts one of the above-listed syllabus assignments
1. Perseids SoSOL initiations workflow that calls LLT Segmentation and Tokenization services and Tufts Annotation and Morphology Services to produce a template for Annotation and present the Alpheios editor interface to the user
1. Student corrects automatic morphological analyses in template and submits to Perseids Review Board/Community
1. Reviewer initiates SoSOL workflow engine to request pre-parse of morphologically annotated sentences from LLT parse service and return to student for curation of syntax.
1. Student corrects and adds to syntactic parse, categorizing corrections
1. Student submits corrections to Perseids Review Board/Community
1. Reviewer accepts as final annotation
1. SoSOL Finalization process submits corrections to LLT corrections service

## Related Workflow Depencencies
* Better support for pedagogical tag sets for treebanking and ability to edit using multiple tag sets at once, saving multiple annotations
* Use of lexical entity and lexical token uris in treebank data
* ...

## Outstanding Questions
1. What is the best way to deal with multi-lingual text in input to the tokenization/segmentation APIs?. It's an edge case, but if the text is from  properly marked-up XML, we should know before we strip the markup for segmentation and tokenization what language it is. We could indicate that in some way. The current default perseus approach to this has been to use tags like <L></L> (e.g. for latin) around the foreign text in stripped output, but that doesn't adhere to any standard and  it wouldn't strictly speaking be plain text anymore. Identification of language should be a pretty straightforward thing using Unicode classes so maybe it isn't a big issue for this to be handled redundantly in the tokenizer. But I also have questions about what it means to have a foreign string in a sentence being annotated for morphology and syntax - I don't see anything in our guidelines about how annotators are supposed to handle that.
 
## Proposed Functionality
An interface through which users can create dynamic syllabi. This interface will link
catalog resources, the source texts, text analysis services, and texts and annotations
managed within the SoSOL editing environment.

The Alpheios Project, in collaboration with the Perseus DL, has done some prototyping of tools for using morpho-syntactically annotated texts to produce dynamic analyses of vocabulary and grammar. These tools leverage the CTS protocol to enable users to work with texts according to their canonical citation schemes. The prototype vocabulary analysis tools are built on the Alpheios XQuery implementation of the CTS API and provide the ability to compare the vocabulary found in one or more “source” texts (by passage citation, or for the text as a whole) with a “target” text (again by passage citation, or for the text as a whole), identifying the words which are unique and common to each. They also provide the ability to see the most frequently used inflections for a passage or text. To perform these analyses they combine the results of automated analyses with the morpho-syntactic annotations in the Perseus treebank data. 

This work will serve as a starting point for the dynamic syllabi module. Some of the improvements to this prototype that we have identified as being necessary include: 
1. performance optimizations 
1. the ability to search a corpus for passages meeting user-supplied thresholds for matching/non-matching vocabulary and grammar
1. the ability to include texts and annotations being managed by the Perseids/SoSOL environment in the computations
1. Identification of common grammatical constructions from morpho-syntactic annotations.

By the end of the grant period it will be possible for a user to specify one or more target text passages from the corpus covered by the Perseus Ancient Greek and Latin treebanks and build up a dynamic syllabus from those target passages which includes: 
1. vocabulary lists 
1. inflection and grammatical constructions 
1. passages from other texts in the corpus which can be used to quiz students on vocabulary and grammar 
1. sentences for morpho-syntactic annotation assignments 
1. passages for translation and translation alignment assignments

Students will be able to create, edit and store their annotations in SoSOL and instructors will be able to review and approve (or reject) those annotations in SoSOL (in both cases leveraging the Alpheios editors as annotation interfaces). Upon completion of the work covered by the syllabus, the student will be able to export their annotations and translations along with the review/approval history as an ePortfolio. Note that we are focusing on the Perseus treebank as the data set for this use case because it provides a good starting set of texts and annotations. As the texts and annotations managed by Perseids grows, they will be automatically included in the resources available for use by this module.

As our goal is for this module to be able to support a wide variety of use cases related to dynamic syllabi, the functionality will not be limited to the use of morpho-syntactic annotations to build a syllabus. It will be possible, for example, to use named entity annotations to identify target passages involving historical or mythological subjects. Development of these and other use cases for dynamic syllabi will be a primary topic explored in the international scholarly
workshop and through the scholarly visits.

## Design Overview

## Status

We are in the process of prototyping dynamic syllabus functionality. We have defined a JSON data structure to express the course syllabus and assignments and developed an interface in Javascript to display the contents of the data structure. We are currently populating the data structure manually but eventually will provide a user interface.  The syllabus display code extends the CITE Kit libraries developed by the Homer Multitext Project (https://bitbucket.org/Eumaeus/citekit). The display pulls text passages identified by CTS URNs in the syllabus datastructure from an instance of the Alpheios CTS API (http://alpheios.net/content/alpheios-cts-api) and archeaological images via Perseus stable URIs (http://sites.tufts.edu/perseusupdates/beta-features/perseus-stable-uris/). We also leverage the Perseus Catalog data to enable us to provide links to Google Books and the Internet Archive for those texts which haven’t yet been made available in machine-readable format.  

## Source Repos
[https://github.com/PerseusDL/perseids_dynamic_syllabus](https://github.com/PerseusDL/perseids_dynamic_syllabus)
## Requirements
* Ability to use automated methods to identify sentences for annotation based upon various criteria
* Improvements to tokenization procedures (e.g. for Latin, automatic split of enclytics)
* Customizations to tokenization procedures
* Use of frequency data or other means to improve automatic morphological analysis during template creation.
* Ability to search texts by criteria (e.g. which use lemma X) and select for alignment
* Ability to customize segmentation approach for alignment (e.g. sentences are not always the right chunk)
* Ability to select which passages to annotate from CTS valid reffs (when the target text is in the publication)
* Ability to support multiple paths through a text to create alternate annotation templates (e.g. choice tags, etc)
* Ability to support both extraction of data from TEI to create template as well as inline marking of annotation features (e.g. as in the segtok inline option)
* See also related [Requirements-For-Editing-While-Annotating](Requirements-For-Editing-While-Annotating)

## Design Ideas

![](http://www.gliffy.com/go/publish/image/5775790/M.png)
http://www.gliffy.com/go/publish/5775790

Notes:

__Template Creation__

* at Step 4, the idea is to mark the TEI elements which should be included or excluded (i.e. one or the other) in segmentation/tokenization (e.g. exclude headers, notes, take path X through choice tags, etc.)
    * by keeping original TEI markup in the passage xml, we enable full editing of the TEI (within the context of the passage)
    * merge back into full TEI XML is isolated to the passage
* at Step 6, embed cts subreferences, anchored to the passage, into the marked tokens.
    * e.g. 1.1:a[1] or 1.1-1.10:a[1]
* between Steps 8 and 9, for alignments will require another X passes through for docs to be aligned
    * note also that alignment template might be created separately and use different tokenization or segmentation algorithms
* Step 11: output are type-specific templates for annotation
    * templates should carry provenance information about marking, segmentation and tokenization

__Edit Workflow__

* Step 3 - assumption is that we can't assume segment (or even token?) identifiers are the same across annotation templates but we can use CTS subreferences to align automatically (and where we can't we can ask the user to help us?). Aligning across subreferences is a generalizable solution because they use the text that is being aligned and it should be straightforward to identify when an alignment can't be made.
    * Ideally we want a solution that is able to work even if:
        * templates were prepared through some other means. 
        * user doesn't _always_ work on things simultaneously
* need to work through this for each of the scenarios listed at [Requirements-For-Editing-While-Annotating](Requirements-For-Editing-While-Annotating)
    * should look specifically at different categories of edits, e.g.
        * those that affect annotation units and subreferences, but not content or markup underlying text (e.g. tokenization, segmentation)
        * those that affect markup  and/or content of underlying text (e.g. insertion of gap tags, correction of typos, etc.) with fall-through impact on annotation units and subreferences
        * those that affect the citation structure

__Some Problems__
* assumes that the selection of the passage is correct from the start -- if it turns out that the segments you want to annotate cross passages, requires restart of process? 
* in theory it could work at the document level for short documents -- large documents would be hard to get reasonable performance
* although it seems like the step of creating the XML annotation templates is unnecessary, i.e. we could just go directly to JSON, I'm wary of being too dependent on the editing tools to work with the files. Some people might prefer to work with the XML, or the templates might be used in another system, etc.

## Notes from 2014-06-23 Discussion
(with @fbaumgardt , @srdee , @LFDM , @balmas)

* agreed to try to move forward with general approach outlined above
* discussed pros and cons of carrying entire CTS urn on each token, vs using a trie approach to indicate urn fragments across a document hierarchy. Decided on a 3rd approach, based upon turtle/n3 prefixes - i.e. specify a prefix for base urn and reference that as necessary. E.g. pseudocode:
```
    ctsurn: "urn:cts:greekLit:tlg0012.tlg001.perseus-grc1"
    and at the document level @n="ctsurn:."
    and at the sentence level @n="ctsurn:1.1-1.10"
    and at the word level @n="ctsurn:1.1@a[1]
```
* next steps:
    * Bridget and Gernot to work together to update treebank and alignment schemas
    * Bridget to provide sample documents
    * Gernot to work on implementing in an editing-time solution in Arethusa
    * Bridget to work on implement in a post-edit validation step in Perseids

## Alternatives to CTS Subreferences

* [OA Selectors](http://www.openannotation.org/spec/core/specific.html#Selectors)

## use cases for alignment of annotations

from email from Marja Vierros:

"layers of same text: when we first tried loading the texts to the annotation service, you gave two versions of the same text for me, one with <sic> and <orig> tags and the other "normalized" version with <corr> and <reg> tags. I then chose to use only the first, but now I'm thinking I would like to have both and work with them as layers of the same text (in a database). In fact, I would then like to add a third layer of annotation (or added in the "original" layer) for my own tag set of "errors". Is it possible to have these two versions produced so that the other copies the annotation from the one which is annotated first (most of the annotation will be the same and it will be a lot of work to annotate the same thing all over again) and then change only the really different parts? A related question to this is also how to handle the gaps and abbreviations <expan>. 
My core idea is to have one version of the text which gives only what the original papyrus has (no expanded parts of the abbreviations, no regularized forms, no supplied forms [this differs from what we have now as regards the supplements and expansions]), the second version with expanded abbreviations, regularized spellings and supplied forms, and a third having certain scribal mistakes specifically tagged (especially those which do not become apparent comparing where the annotations of the first and second layer differ (which would detect for example dative for genitive or subjunctive for indicative, but not spelling errors that reflect phonology and education of the scribe)."

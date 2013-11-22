(For origination of this discussion, see mail thread started at [https://elist.tufts.edu/wws/arc/perseids-dev/2013-11/msg00017.html](https://elist.tufts.edu/wws/arc/perseids-dev/2013-11/msg00017.html))

The discussion on approaches to segmentation, tokenization and synchronization of texts and annotations touches on a number of different problems that we are facing as we try to support textual annotation at a scale that is increasing simultaneously in various directions --  numbers and locations of annotators, multiple types of annotations, multiple contexts and goals for annotation, multiple sources of texts being annotated, etc.

The following is just small subset of the use cases that we know we want to support:

* Annotate an entire text.
* Annotate one or more selected passages (i.e. as identified by canonical citation) 
* Annotate different phenomena simultaneously (e.g. morpho-syntax, meter, named entities,...)
* Annotate and Curate simultaneously (where “Curate” means to improve the markup and correct OCR, typos, etc. of the text being annotated) 
* Annotate multiple interpretations of the same text (e.g. in the case where the extant text is unclear and multiple transcriptions are possible)
* Allow for chains of annotations which build upon each other
* Support parallel streams of annotation and curation on a text
* Supply an alternative for an isolated annotation done by someone else
* Correct/improve your own annotations
* Trace the version history of an annotation, including motivation, editorial cycles and authorities consulted
* Combine texts and annotations in contextualized views that apply annotations to the text, filtered by any combination of metadata about the annotations and the details of the annotations themselves.
and so on and so on...

(We also want to be able to apply all of the above to non-canonical texts, i.e. sentences created for pedagogical purposes, etc., but for the sake of argument let’s assume that any solution we come up with for the canonical text case can be sufficiently applicable to the other).

It’s important to note that for any or all of the above, work on any given target text, object, etc. might be done concurrently by a single person working in isolation, by multiple students in a classroom setting, or a distributed crowd of people.

I think it’s also important to note that for any or all of the above, the source provider and digital characteristics of the texts being annotated may vary. In addition to the texts already maintained in our corpus, we’d also like to be able to annotate texts which may not be fully available to us in machine-actionable form, whether because they are under copyright or because they aren’t yet scanned, etc.

I’m fairly certain that there is not a single one-size-fits-all solution for each scenario, but I think general agreement on best practices and reference implementations that adhere to them will go along way to facilitating compatibility and shareability of data across approaches.

I also think some of the problems we find ourselves trying to solve now are at least in part due to the fact that we are still lacking some of the fundamental infrastructure to do the type of work we want to do. Neel and Chris have given us a really clear vision of what we need to do in terms of defining stable, resolvable identifiers for the texts and objects that we’re working with, and we need to follow that path further and apply semantic reasoning techniques to achieve what we need to.

I think we’re all in agreement that using standard, resolvable identifiers for the data points in the workflow that are NOT in and of themselves dependent upon mutable data can go along way to alleviating some of the problems of sharing data across distributed systems and approaches.

We have a huge start on this with the CTS text identifiers and now we need to take the next step for a number of other data points. In addition to texts and text passages, we need stable and resolvable identifiers for 

* lexical entities
* lexical tokens
* morphological analyses
* metrical analysis
* morphological stems
* and so on….

And we need a set of standard ontologies for for describing how these things are all related.

Having these will allow us to put together stable points of reference that we can use to anchor our annotations and enable them to better withstand change at multiple levels.  (See related discussion and much better elucidation of this with graph from Gernot at [https://elist.tufts.edu/wws/arc/perseids-dev/2013-11/msg00033.html](https://elist.tufts.edu/wws/arc/perseids-dev/2013-11/msg00033.html) )

For example, taking just one scenario Giuseppe has identified - a case where we want to annotate a concept that has multiple possible representations: εἴπερ or εἴ περ 

So we have in our TEI transcription of the text:

`<p>... εἴ περ …</p>`

If we have inventories of distinct Greek lexical tokens, with each token having an identifier and a normalized human readable label for that token, we could identify each of the above possible representations of this concept as follows (all rdf vocabulary and identifiers are provisional for sake of argument):

`urn:cite:perseus:grclextok.lex12345.1 hasNormalizedLabel ‘εἴπερ’`
`urn:cite:perseus:grclextok.lex56789.1 hasNormalizedLabel ‘εἴ περ’`

And the lexical entity 

`urn:cite:perseus:grclexent.lex24302.1 hasNormalizedForm ‘εἴπερ’`

We can say:

`urn:cite:perseus:grclextok.lex12345.1 isFormOf urn:cite:perseus:grclexent.lex24302.1`
`urn:cite:perseus:grclextok.lex56789.1 isFormOf urn:cite:perseus:grclexent.lex24302.1`

And we can use these identifiers in the treebank annotations rather than referring to strings from the source text, e.g.

`<sentence id=”1” doc_id=”urn:cts:greekLit:tlgxxxx.tlgyyyy.perseus-grc1” subdoc=”1.1-1.3”>`
`    <word id=”1” form=”urn:cite:perseus:grclextok.lex56789.1” 
        lemma=”urn:cite:perseus:grclexent.lex24302.1”/>`
`    ...`
`</sentence>`

And later on, if someone decides that ‘εἴ περ’ in the source text really was a typo and not an alternate spelling, and we try to apply our annotation of ‘εἴ περ’ but don’t find that specific set of characters in the version of text we are applying it to, the system can make educated guesses about what to do by traversing a graph of the alternate normalized forms of the lemma urn:cite:perseus:grclexent.lex24302.1 to look for matches in the text (or even easier, if the two alternatives are also linked via an owl:sameAs statement).

And because the annotations themselves are anchored at the level of the citation to urn:cts:greekLit:tlgxxxx.tlgyyyy.perseus-grc1:1.1-1.3, we can make similar educated guesses when it comes to applying the annotations to alternate editions of the same work, and so forth.

Although this is an extremely simple example, and I’m sure there will be some cases we just cannot resolve automatically after-the-fact this way, for Perseids at least, I’d like to take a leap of faith and say that this approach, in combination with other approaches to track provenance (and in some cases preserve intermediate data sets in the annotation workflow) is worth pursuing for Perseids because I don’t think it’s realistic to expect that in all cases we can keep every annotation made on every text completely in sync at all times with all variations past present and future on that text. 

A step we really need to take soon is to come up with a reasonably representative sample of some scenarios that are likely to occur (and maybe a set of sample edge cases) and carry them through to see what data points we will need to link, by what ontologies, and where we will run into problems.

On the topic of provenance and intermediate data sets - an example of just one workflow I envision supporting in Perseids (this is the case where we have the source text in our system to start with) goes something like this:

1. User selects a passage, identified by CTS URN, for annotation and indicates their preferences for tokenization and segmentation etc.
    * N.B. preferences for tokenization and segmentation can run the gamut from preferences for a specific type of annotation, e.g. handling of punctuation in a treebank, to strategies for following app crit markup to different approaches for different types of annotation (e.g. syntax vs meter)
1. System checks to see if we already have a version of that particular passage text (stored and identified by CTS URN) which has been tokenized and segmented according to those preferences (as recorded in provenance metadata stored with or linked to it). 
1. If so, System checks the provenance metadata of the tokenized version to see what version of the source text was used to create it and compares that to the current version. If they’re the same, we can skip these steps and retrieve the cached version for the user to annotate. (We also use the provenance metadata stored for the cached version to identify our specific annotation target for the new annotation).
1. If they’re different, we need to create a new template for the latest version, recording all necessary provenance metadata about source version, tokenization and segmentation algorithms.

And later, when we want to apply those annotations to a new version of the text, we then have the possibility of using the provenance information to guide our decisions about if/how and where to apply them. (The same information can also be used to guide decisions about publication, etc.)




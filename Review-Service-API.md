# Use Cases
1. simple identification of differences between two annotations
1. review of differences be filtered by the type of change
    * e.g. for treebanking, identify places where we changed tokens (and / or word ids) while ignoring changes to things like pos and head, and vice-versa
1. comparison against a single "gold standard" and application of a score or grade
1. comparison against a set of alternate versions

# Previous Implementations
## Perseus Hopper Scoring Code
1. IA:  percentage of sentences with all relationships and head identifications made correction (with morphology excluded) 
1. MorphScore: ( number of individual morph characteristics correctly identified) / (number of words * 9)
1. TreeScore:  (( number of relationship tags correctly identified)  + ( number of head words correctly identified ) ) / (number of words * 2)
    * in the calculation of number of relationship tags correctly identified, deducted only once for each unique misidentification in any given *sentence* 

# API Considerations
## Inputs
* annotation+ for grading
* gold standard+ for comparison
* algorithm identification/customizations
    * GH: What do you mean with algorithm identification/customizations? The scoring/grading mechanisms? Confer the Questions section, it might be better to separate comparison and grading altogether.

## Outputs
* itemization of differences/errors
* scores

## Consumers
* Perseids
* eLeaning tools
* scholars (inter annotator agreement)
* assessment services 
* ...

## Questions
1. is a comparison service the same as a grading service?
    * GH: I think no. They might more often than not be used in conjunction, but grading is a layer on top, that works with output of a comparison. Also adds flexibility to use different grading services (from simple scoring to more NLP-guided tools, that try to make some sense out of differences [highly language specific])
1. should service accept both text and uris in input or just uris?
    * GH: Both, to compare unsaved changes on the fly during an annotation sequence.
1. What input/output formats supported? JSON and XML?
1. what role do tag customizations (i.e. for treebanking play)? For example, if comparing against a set of annotations, do we need to be able to restrict comparison to annotations that used the same tag set?
    * GH: As noted in Use Cases 2) we can always review selected things only, in such a case head and POS only. One could argue that heads are more important anyway. - Labels could still be compared if the customizations are mapped back to some sort of standard (the Prague label set e.g.) - Hint for the future: Giuseppe's suggestions about creating multi-layered label sets comes also into play here. Very short explanation: He suggests e.g. a genetive proper label, that contains another layer for more fine-grained genetive analysis (e.g. a _possessivus_ or _qualitatis_). If the gold standard has _gen.qual._ and the annotation under review has only _gen.proper_ we have another kind of error as when the annotation had SBJ or something like that.
1. Should we look at some standards for enabling integration with LMS ?
    * [IMS Global/QTI](http://www.imsglobal.org/specifications.html)
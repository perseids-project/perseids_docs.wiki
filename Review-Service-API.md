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

## Outputs
* itemization of differences/errors
* scores

## Consumers
* Perseids
* eLeaning tools
* scholars (inter annotator agreement)
* ...

## Questions
1. is a comparison service the same as a grading service?
1. should service accept both text and uris in input or just uris?
1. What input/output formats supported? JSON and XML?
1. what role do tag customizations (i.e. for treebanking play)? For example, if comparing against a set of annotations, do we need to be able to restrict comparison to annotations that used the same tag set?
1. Should we look at some standards for enabling integration with LMS ?
    * [IMS Global/QTI](http://www.imsglobal.org/specifications.html)
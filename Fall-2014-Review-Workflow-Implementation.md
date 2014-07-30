## Supported Workflow: Compare one or more documents submitted for review against a gold standard
1. Reviewer goes to community/board review screen and selects one or more treebank documents for review.
2. Reviewer selects a "gold standard" version for comparison from his own workspace. 
3. Reviewer views the selected set of documents and gold standard in Arethusa. 
4. Reviewer can optionally edit any of the annotations (but not the gold standard)
5. Reviewer can optionally comment on treebank annotations at the level of the sentence.
6. Reviewer saves changes. Each treebank document is saved back to its original document in Perseids (and not the merged file of all selected documents)
7. From within Perseids reviewer returns document to student. (i.e. votes to "reject")
8. Student can review comments at the document level in Perseids.
9. Student can review comments at the sentence level in the list view in Perseids.
10. Student loads treebank document into Arethusa.
11. Student can compare their version against the gold standard that was used for the review and see the errors/differences highlighted but not the details of the gold standard.
12. Student can see reviewer comments in the same view as the tree.

## Implementation details - Design B: without dependency on new schema

### Perseids
* enables api to comments for an identifier (get, create, edit)
* provides interface for reviewer to select multiple documents to review in arethusa
* provides interface for reviewer to select a document from their own workspace to use as a gold standard
* supplies identifier of gold standard doc in link to arethusa
* provides link to Arethusa using multiple doc params, one for each selected document
* provides support for specification of format file url in `@format` attribute of a treebank template
    * ideally provides a UI for management of different formats ... not likely to be done by Sept.

### Arethusa
* provides a comments plugin that allows a user to create and view comments at the "chunk" level of a document
    * uses perseids API to retrieve and store comments
    * uses a naming convention to insert sentence and token id into comments 
* reviewPlugin retrieves gold standard via treebank retriever by passing a 'gold' parameter as the doc
* reviewPlugin supports 2 modes (specified in app config) 1) show everything in gold standard or 2)just highlight diffs (errors) in original version


## Implementation details - Design A: with dependency on new schema

### Perseids
* supports new treebank schema
* optionally enables edit of documents in "review" status as a board/community setting
* provides interface for reviewer to select multiple documents to review in arethusa
* provides interface for reviewer to select a document from their own workspace to use as a gold standard
* inserts link to gold standard in the documented selected for review
** TBD vocabulary term to type the link to the gold standard
* provides link to Arethusa using multiple doc params, one for each selected document
* adds display of comments in treebank files to list view
* upon save parses comments in treebank file and creates document-level comments for each

### Arethusa
* supports new treebank schema
* provides a comments plugin that allows a user to create and view comments at the "chunk" level of a document
* treebankPersister inserts comments (added by comments plugin) into treebank xml upon save (new schema)
* reviewPlugin retrieves gold standard from url specified in xlink:href of TBD type link in treebank file
* reviewPlugin supports 2 modes (specified in app config) 1) show everything in gold standard or 2)just highlight diffs (errors) in original version
* LLT review service needs to be updated to accept POST

## Outstanding questions
* Do we need unique identifiers for comments? Seems like probably so... maybe SoSOL inserts into comments upon save linking to entries in db?
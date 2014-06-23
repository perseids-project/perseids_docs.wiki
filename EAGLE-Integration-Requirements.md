## EAGLE/Perseids Integration

[Requirements Statements](https://docs.google.com/document/d/1Hqb7J6dSEo8Vfv4LRzzuRqStrYhXPihgoLSZNpTgZC4/edit?usp=sharing)

### Notes from 2013-06-19 Discussion
@PietroLiuzzo @balmas

* Work on improving Perseids review workflows will be taking place this summer. This is when we will work in changes needed on the Perseids side for the Eagle interaction. These changes include:
    * the ability for the finalization step to include a POST submission to the Eagle MediaWiki
        * an open question here is how the authentication between Perseids and MediaWiki will take place for the POST.  I still need to investigate the options.  It could be that we start with a manual step that requires login to the MediaWiki by the finalizing board member on the Perseids side.
    * ability to do a direct submission to the board from Eagle (without requiring the user to fill out the submit form)
    * UI improvements to the Perseids review screens to make them easier to use and avoid any requirements for XML knowledge by reviewers.
    * If feasible, Perseids to use metadata from Eagle entity to display any images linked to the translations in both edit and review screens.

* Agreed that we should have a separate board in Perseids for handling Eagle submissions. Pietro will begin agitating among the Eagle participants for members of the board.
    * we will try to start testing this with Pietro as board member as development occurs throughout the summer

* We still need to work through details of if/how we want to allow for future edits to occur on Eagle publications that go through the Perseids workflow. We could consider any of the following:
    * once a submission goes through the Perseids workflow it can only be edited in Perseids (i.e. Eagle wiki editing option is no longer available for it)
    * Eagle wiki sends all updates directly to the Perseids Eagle board, but edits still can occur in Eagle.
    * Perseids always takes the latest text from Eagle, and disallows edits to Eagle publications that don't come through Eagle.

* Other notes:
    * it would be ideal if the Eagle MediaWiki api could support a request that retrieved metadata and just a single specific translation for an entity. We've confirmed that the mediawiki API doesn't currently support this though.  We will try to work around this on the Perseids side if we can.

### Questions
1. what security controls do we support on out-of-band communication between EAGLE and Perseids APIs?

### Assumptions and General Requirements

### Identifiers
1. All inscriptions available for editing across platforms will have TM identifiers assigned to them.
2. The TM identifier will be the cross-platform identifier representing the abstract inscription
3. Perseids will assign URN identifiers to new translations created and edited on the Perseids platform. These identifiers will include the TM id as a component (e.g something like urn:dts:tm:179252.perseids:fre1)
4.Translations created on the EAGLE platform and edited on Perseids will include any EAGLE-specific identifiers for those translations as well as the Perseids identifier.
 
### E-P01 Add translation to Wikibase and Perseus via Perseids

#### EAGLE
1. To enable browsing of EAGLE inscriptions in Perseids  EAGLE must provide a list of TM identifiers and related information about each identifier (via OAI-PMH or a RESTful API) 
   1. minimum metadata required: identifier, inscription title, ...? 
   2. optional meatadata: links to inscription images, ...?

### Perseids
1. To enable browsing of EAGLE inscriptions in Perseids, Perseids must retrieve lists of inscriptions and metadata from EAGLE and make it available for selection in the Perseids UI 
2. If links to inscription images are provided by EAGLE, Perseids should display these images in its the XML transcription interface
3. Must offer option to work on a translation without an accompanying transcription 

### E-P02 Add translation to Wikibase and Perseids via Wikibase

#### EAGLE
1. Use Perseids API to create a new empty translation item in Perseids, supplying the TM identifier, and metadata (same required/optional metadata as in list for browsing inscriptions)
2. Provide API to MWA for notification of updates ?

### Perseids
1. To enable browsing of EAGLE inscriptions in Perseids, Perseids must retrieve lists of inscriptions and 
2. Call TBD EAGLE API as EAGLE inscription moves through the review workflow

## E-P03 Flag new contribution in Wikibase

#### EAGLE


#### Perseids

## E-P04 Validate new contribution

#### EAGLE


#### Perseids

## E-P05 Edit translation in Wikibase via Perseids (translation was created in Perseids?)

#### EAGLE
1. Use Perseids API to create a new translation item in Perseids, supplying the TM identifier, metadata (same required/optional metadata as in list for browsing inscriptions) 
2. Provide API to MWA for notification of updates ?
 
#### Perseids
1. Support Create API with initial contents of Translation XML

## E-P06 Edit translation in Wikibase via Wikibase (translation was created in Perseids?)

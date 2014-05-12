## EAGLE/Perseids Integration

[Requirements Statements](https://docs.google.com/document/d/1Hqb7J6dSEo8Vfv4LRzzuRqStrYhXPihgoLSZNpTgZC4/edit?usp=sharing)

### Assumptions and General Requirements

### Identifiers
1. All inscriptions available for editing across platforms will have TM identifiers assigned to them.
2. The TM identifier will be the cross-platform identifier representing the abstract inscription
3. Perseids will assign URN identifiers to new translations created and edited on the Perseids platform. These identifiers will include the TM id as a component (e.g something like urn:dts:tm:179252.perseids:fre1)
4.Translations created on the EAGLE platform and edited on Perseids will include any EAGLE-specific identifiers for those translations as well as the Perseids identifier.
 
### E-P01 Add translation to Wikibase and Perseus via Perseids

Technical Requirements:

#### EAGLE
1. To enable browsing of EAGLE inscriptions in Perseids  EAGLE must provide a list of TM identifiers and related information about each identifier (via OAI-PMH or a RESTful API) 
   1. minimum metadata required: identifier, inscription title, ...? 
   2. optional meatadata: links to inscription images, ...?

### PERSEIDS
1. To enable browsing of EAGLE inscriptions in Perseids, Perseids must retrieve lists of inscriptions and metadata from EAGLE and make it available for selection in the Perseids UI 
2. If links to inscription images are provided by EAGLE, Perseids should display these images in its the XML transcription interface



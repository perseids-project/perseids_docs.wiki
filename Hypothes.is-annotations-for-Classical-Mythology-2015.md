# The project

You'll be annotating passages in **"A Dictionary of Greek and Roman Biography and Mythology"** by William Smith aka **.  Please use this [special set of links](http://perseids.org/sites/smiths) for access to the passages for annotation.

The questions we're interested in answering are:

* Who is this character?
* Where is this character?
* What is this character's relationship with other characters in the text.

# Prerequisites

1. [Install hypothes.is](#install-hypothesis)
2. Get familiar with [using hypothesis](#use-hypothesis)
3. Review [annotation tips](#annotation-tips)
3. You will be assigned an entry in **Smith's Dictionary**  Please use this [special set of links](http://perseids.org/sites/smiths) for access to the passages for annotation.

# Workflow

1. Annotate a person mentioned in the Smith's entry with the Stable Identifier for that person
  1. Highlight a person name to initiate an annotation.
  2. Locate the [stable id of the person resource](#smiths-stable-ids) and add it to the annotation
  3. add keywords: 
    1. **person** to identify this as a person annotation
    2. **PSN** to identify the annotation was created for **"Perseids Social Network"**.
  4. Set annotation to **public**.
  5. Save
2. Annotate the relationship the main subject of the Smith's entry to a person mentioned in the text
  1. Highlight a person name to initiate an annotation.
  2. Add the [relationship keyword](#relationship-keywords) as the body of the annotation
    1. NOTE that you are describing the relationship of the main subject to the highlighted person so be sure to use the term that describes the relationship in that order. For example if the text describes someone as "the grandfather of" the subject of the Smith entry, you would enter the relation as "granddaughter" or "grandson"
example: If you are annotating the Smith entry on Athena, the relationship annotation with Zeus would have the keyword "daugther"
  3. add keywords:
    1. **relation** to identify this as a relation annotation
    2. **PSN** to identify the annotation was created for **"Perseids Social Network"**.
    3. Save
3. Annotate the bibliographic reference as an attestation of the relationship annotated in (2)
  1. Highlight the text indicating the relationship (e.g. "was the son of")
  2. Locate the [Stable CTS URN identifier for the bibliographic reference](#finding-stable-ids-for-attestations) and add it to the annotation. In most cases, you can simply click on the linked reference to Perseus, open it in a new tab, and find the Citation URI in the righ-hand column of the Perseus display
  3. Locate the URI for the relationship annotation created in (2) and add it to the annotation (on a new line)
  4. Add keywords:
    1. **attestationOf** to identify this as an attestation annotation
    2. **PSN** to identify the annotation was created for **"Perseids Social Network"**.
  5. Save
5. Annotate other characterizations of a person
  1. Highlight the text indicating the person name
  2. On Perseus, use the top right hand corner search box to search for your mythological figure's name.
Beware of homonyms! Many figures share the same name in ancient mythology.
Example: A search for Glaucus (in a case where you mean to search for the son of Sisyphus) returns entries on Glaucus of Carystus and Glaucus' exchange with Diomedes in the Iliad. Also returns a passage of Strabo, 9.2.24 describing how Glaucus of Potniae (the son of Sisyphus) was torn up by his own mares. Since this passage describes the figure you are looking for, select the Greek word that corresponds to "torn up" (διασπασθέντα) as a characterization.
  3. [Locate the Stable CTS URN identifier for the characterization reference](#annotating-characterizations) (in this example the CTS URN for the Strabo text) and add it to the annotation
  4. Copy the Citation URI from the Perseus page on which you found the text.
E.g.
http://data.perseus.org/citations/urn:cts:greekLit:tlg0099.tlg001.perseus-eng1:9.2.23

   5. Append the actual text you want to reference, separating with an @

E.g.
http://data.perseus.org/citations/urn:cts:greekLit:tlg0099.tlg001.perseus-eng1:9.2.23@torn to pieces

   6. copy this full URI into the body of the annotation

4) put the the source text in focus

5) Copy the Citation URI of the source text

E.g
http://data.perseus.org/citations/urn:cts:greekLit:tlg0099.tlg001.perseus-grc1:9.2.23

6) find the Greek (or Latin) text you want to reference, appending it to the URI separating with an @

E.g. http://data.perseus.org/citations/urn:cts:greekLit:tlg0099.tlg001.perseus-grc1:9.2.23@διασπασθέντα

4. Add keywords:
    1. **characterizationOf** to identify this as an characterization annotation
    2. **PSN** to identify the annotation was created for **"Perseids Social Network"**.
  5. Save 

You can see an example of a characterization annotation here: <https://hypothes.is/a/jOJThDyQQsau1nUccGvlOQ>

6. Annotate place names
  1. Highlight the text indicating the place name
  2. Locate the [Stable identifier for the place name](#annotating-places) add it to the annotation
  3. Add keywords:
    1. **place** to identify this as a place annotation
    2. **PSN** to identify the annotation was created for **"Perseids Social Network"**.
7. Load the hypothes.is annotation ids into a Google spreadsheet to be imported into Perseids.

![](http://www.gliffy.com/go/publish/image/8865223/L.png)

# hypothes.is

[hypothes.is](http://hypothes.is) is a browser extension 
( aka a web-app that runs on any web-page ) used to annotate text.

## Install hypothes.is 

### Chrome

1. Go to [http://hypothes.is](http://hypothes.is)
2. Click **Install Chrome Extension**

### Firefox

1. Go to [http://hypothes.is](http://hypothes.is)
2. From the application menu go to 

		View > Toolbars > Bookmarks Toolbar

3. Drag and drop the **Launch Hypothesis** button onto the Bookmarks Toolbar

### Open hypothes.is

If hypothes.is doesn't open automatically, open it manually.

In Chrome click its icon.

![hypothes.is Chrome launch](https://raw.githubusercontent.com/PerseusDL/perseids_docs/master/joth/screenshots/chrome_icon.png)

In Firefox click **Launch Hypothesis** from your bookmarks toolbar.

![hypothes.is Firefox launch](https://raw.githubusercontent.com/PerseusDL/perseids_docs/master/joth/screenshots/firefox_launch.png)

You know hypothes.is is open if you see a comic text bubble 
and a red eye icon on the right side of your browser window.

### Create a hypothes.is account

1. Click **Create an account** in hypothes.is.
2. Fill out form.
3. Check your email.
4. Click the account validation link hypothes.is sent you.

You have an activated account!

### Use hypothes.is

1. Highlight a name and click the pen icon hovering over the highlight.

![hypothes.is highlight](https://raw.githubusercontent.com/PerseusDL/perseids_docs/master/joth/screenshots/highlight.png)

2. A form will open on the right side of your browser window. 
3. Fill out the form providing the relevant stable id and keywords.

![hypothes.is annotation](https://raw.githubusercontent.com/PerseusDL/perseids_docs/master/joth/screenshots/annotation.png)

**We consider all data added to this form an annotation**.

Be sure your keywords are properly separated.
Hit the "Enter" key after every keyword.


You will have to make your hypothes.is annotations public in order for the data to be imported later on. 
You have to be logged in to see the public icon.


# Smiths Stable IDs

For the the main subject of an annotation, you can find the Stable ID just under the entry on the page you are annotating:

![](https://raw.githubusercontent.com/perseids-project/perseids_docs/master/joth/screenshots/smithsperseids.png)

If looking up identifiers for other characters/persons in the regular Perseus  **[Smith's Dictionary](http://www.perseus.tufts.edu/hopper/text?doc=Perseus:text:1999.04.0104)**,  you can find them here:

![](https://raw.githubusercontent.com/perseids-project/perseids_docs/master/joth/screenshots/smithuri.png)

* Use the shortened id. **plutarchus-bio-1** is preferred over **P.33.plutarchus-bio-1**


# Revisiting your annotations

To navigate back to the page from your annotations, click the little Hypothes.is comment widget to open the Hypothes.is panel (if using Firefox, click your Launch Hypothes.is toolbar link first). 
Sign-in, click on your login name, and then the 'My Annotations' link. 

Or you can get to this page directly by using the url https://hypothes.is/stream?q=user:youruserid (replacing 'youruserid' with your actual id...).  
You should see your saved annotations. 
Click on the link to Dictionary of Greek and Roman names in one of the and you will be back on the page you started annotating, with your annotations visible.

# Stable ids

Most of your annotations will include an id to some resource.
A resource will most likely be a source text, an image, a gazetteer entry, etc.

Resources on a web-page are not the web-page itself.
That means **the id of the resource is not always the URL** where you found it.
The same resource can be shown on different web-pages which all have different URLs.

You want to be sure to use the resource's **stable id** instead of the URL.
A stable id is the resource's permanent, unique id, which is independent of any web-page where it may be displayed.

What this stable id looks like is up to the creator of the service that hosts the resource.  
They all look a little different and are retrieved in different ways.

[Here is a reference for locating the **stable ids** of different resources.](https://github.com/PerseusDL/perseids_docs/wiki/Stable-Identifiers)

# Annotation Type Tags
Add a keyword to each annotation indicating its type.

* relation
* place
* person
* attestationOf
* characterizationOf

# Relationship Keywords

Here's a list of relationship keywords we'll be using in the body of the annotations

* AdoptedFamilyRelationship
* Ancestor
* Aunt
* Brother
* Child
* ClaimedFamilyRelationship
* Companion 
* Cousin
* Daughter
* Descendent
* Enemy 
* Father
* FosterFamilyRelationship
* Grandchild
* Granddaughter
* Grandfather
* Grandmother
* Grandparent
* Grandson
* GreatGrandfather
* GreatGrandmother
* GreatGrandparent
* Household
* Husband 
* InLawFamilyRelationship
* IntimateRelationship
* MaternalFamilyRelationship
* Mother
* Nephew
* Niece
* Parent
* PaternalFamilyRelationship
* Protege
* Sibling
* Sister
* Slave
* Son
* StepFamilyRelationship
* Uncle
* Wife

It's important to keep keywords regular across annotations.
The keyword **Companion** should always be **Companion** and not **companion** or **COMPANION**

This will make the data created by everyone consistent and therefore easier to analyze and visualize.

Remember to add the keyword **PSN** to each annotation we create to identify the annotation as one created for **"Perseids Social Network"**.

## One resource id per annotation

We may have to link multiple resources to the same name.
That means highlighting existing highlights with hypothes.is.
It may feel strange, but it is perfectly ok.

For example, a mythological character might have a **[Smith's Dictionary](http://www.perseus.tufts.edu/hopper/text?doc=Perseus:text:1999.04.0104)** entry, and an image of that character in Perseus's artifact collection.
**Every linked resource should have its own separate annotation.**
It keeps the data we're generating more regular, which will be easier to analyze and visualize later.

## Same name in multiple places

**Each time a name appears it must be annotated.**

After annotating a name the first time use your browser's text search feature ( open it with control+F or command+F ) to find other occurrences.

**Annotate all other occurrences the same as the first.**

Be careful with your first annotation.
Don't accidentally multiply an error!

## Annotating Places

Use the [Pleiades Gazetteer](http://pleiades.stoa.org/) as the source for stable identifiers for place names, via the following steps:

1. Open a new window or tab in your browser
2. Navigate to [http://pleiades.stoa.org/](http://pleiades.stoa.org/) 
3. Enter the name of the place (in English) in the Search box and click Search
![](https://raw.githubusercontent.com/PerseusDL/perseids_docs/master/joth/screenshots/pleiades1.png)
4. Browse the search results 
5. If you have found the right place, copy the Canonical URI (which can be found near the top of the page)
![](https://raw.githubusercontent.com/PerseusDL/perseids_docs/master/joth/screenshots/pleiades2.png)
6. Return to the tab with the Smith's dictionary and Hypothes.is enabled
7. Paste the Canonical URI of your place as the body of your annotation
8. add the keywords 'place' and 'PSN' in the tags

## Finding Stable IDs for Attestations

1. Go to www.perseus.tufts.edu
2. In the top right search window, type the Bibliographic Citation (e.g. Liv. 35.34)
  1. if no results found, try removing any range (e.g. if the citation is Liv 35.34-35.35, try just Liv 35.34) and try again   
  2. if no results found, try to figure it out from the options available here http://www.perseus.tufts.edu/hopper/abbrevhelp)
3. Copy the citation URI found in the right-hand column on the Perseus page and paste in the body of your annotation
4. add the keywords 'attestationOf' and 'PSN' in the tags

## Annotating Characterizations

Objective: trace the characterization of a mythological figure in the ancient sources

1. Go to www.perseus.tufts.edu
2. In the top right search window, type the name of the mythological figure you are annotating
3. Within the search results, find significant words and expressions that describe your figure
>e.g. "rabiem" (enraged) describes Scylla in Vergil's Aeneid 1.200
>Use this entry as model:http://perseids.org/sites/joth/#book/urn:cts:pdlrefwk:viaf88890045.003.perseus-eng1/read/urn:cts:pdlrefwk:viaf88890045.003.perseus-eng1:S.scylla_1
4. Enter the Greek or Latin word that describes your figure with an English translation in the body of your annotation
5. Copy the citation URI found in the right-hand column on the Perseus page and paste in the body of your annotation as well
6. add the keywords 'characterizationOf' and 'PSN' in the tags

## Annotation Tips

* Use a text editor to gather the data before creating hypothes.is annotations.

Here's a sample of what I'm talking about
 
	# Abro'ta
	abrota-bio-1
        person PSN
	
	Onchestus
	onchestus-bio-1
	person PSN

	Onchestus
        Father
	relation PSN
	
	Megaris
	http://pleiades.stoa.org/places/570470
	place PSN
	
	Nisus
	nisus-bio-1
        person PSN

	Nisus
        Husband
	relation PSN
	
        grc:διασπασθέντα 
        eng:torn apart


Seeing all of the data you will be adding as annotations in this format will make spotting errors easier.
 
Think of it as your first draft.

# Add hypothes.is annotation links to Google spreadsheet

### Create a new Google spreadsheet from a template.

1. [Open this template](https://docs.google.com/spreadsheet/ccc?key=0AsEF52NLjohvdGo4dDU3RnR6TmZzbTF1aFpWcFY3bmc&usp=sharing#gid=0).

2. Copy it.

		File > Make a copy...

3. Give the spreadsheet a name.
4. Click the **green spreadsheet icon** in the upper-left corner of any Google spreadsheet; it will open a list of all spreadsheets you can access.
5. Open the newly created spreadsheet.

### Publish the spreadsheet.
1. Open the spreadsheet.
2. From the menu select **File > Publish to the Web**
3. Click **Start publishing**.

![Publish](https://raw.githubusercontent.com/PerseusDL/perseids_docs/master/joth/screenshots/publish.png)

### Add your hypothes.is annotation links to the spreadsheet
Delete the sample row.

![Delete row](https://raw.githubusercontent.com/PerseusDL/perseids_docs/master/joth/screenshots/delete_line.png)

Put the stable id of the **[Smith's Dictionary](http://www.perseus.tufts.edu/hopper/text?doc=Perseus:text:1999.04.0104)** entry in the **Hero** column.

![Hero id](https://raw.githubusercontent.com/PerseusDL/perseids_docs/master/joth/screenshots/id_on_every_line.png)

Put the annotation's id, it's a URL, in the **HypothesisLink** column.
Open the annotation in hypothes.is and get its id here.

![hypothes.is annotation id](https://raw.githubusercontent.com/PerseusDL/perseids_docs/master/joth/screenshots/annotations_id.png)

# Use Perseids to import spreadsheet data

[Please follow this guide](https://sites.tufts.edu/perseids/instructions/uploading-googlespreadsheet-data-as-annotations/).

#**Place Annotations: Typing an Open Annotation in JSON-LD**

**1. Copy the following in a text document:**
#
{
  "@context": "http://www.w3.org/ns/oa-context-20130208.json",  
  "@id": "Thebes Glaucus",   
  "annotatedBy": {
    "@type": "foaf:Person",  
    "@id": "http://sosol.perseids.org/sosol/users/Marie-Claire%20Beaulieu"   
  },
  "@type": "oa:Annotation",  
  "dcterms:title": "Identifies Potniai as the town in which Glaucus gets devoured by his mares",  
  "annotatedAt": "2015-12-01",  
  "motivatedBy": "oa:identifying",  
  
  },  
  "hasTarget": {  
    "@id": "Potniae-Glaucus#target-1",  
    "@type": "oa:SpecificResource",  
    "hasSelector": {  
      "@id": "Potniae-Glaucus#target-1-sel-1",  
      "@type": "oa:TextQuoteSelector",  
      "exact": "Potniae",  
      "prefix": "he lived at",   
      "suffix": ", despised the power of Aphrodite"  
    },  
    "hasSource": {  
      "@id": "urn:cts:pdlrefwk:viaf88890045.003.perseus-eng1:G.glaucus_1"   
    }  
  },  
  "hasBody": [  
    {  
      "@id": "http://pleiades.stoa.org/places/541070#this"  
  ]  

**2. Customize with the appropriate information for the annotation you are creating**

{
  "@context": "http://www.w3.org/ns/oa-context-20130208.json",  

  "@id": "Potniae Glaucus", **create a short ID for your annotation. It must be unique for each annotation**
  "annotatedBy": {  

    "@type": "foaf:Person",  

    "@id": "http://sosol.perseids.org/sosol/users/Marie-Claire%20Beaulieu" [How to find your identifying URL on Perseids](#how-to-find-your-identifying-rtl-on-perseids).   

  },  

  "@type": "oa:Annotation",  

  "dcterms:title": "Identifies Potniai as the town in which Glaucus gets devoured by his mares",  

  "annotatedAt": "2015-12-01",  

  "motivatedBy": "oa:identifying",  

  
  },  

  "hasTarget": {
    "@id": "Potniae-Glaucus#target-1",
    "@type": "oa:SpecificResource",
    "hasSelector": {
      "@id": "Potniae-Glaucus#target-1-sel-1",
      "@type": "oa:TextQuoteSelector",
      "exact": "Potniae",
      "prefix": "he lived at", 
      "suffix": ", despised the power of Aphrodite"
    },
    "hasSource": {
      "@id": "urn:cts:pdlrefwk:viaf88890045.003.perseus-eng1:G.glaucus_1" 
    }
  },
  "hasBody": [
    {
      "@id": "http://pleiades.stoa.org/places/541070#this"
  ]

How to find your identifying URL on Perseids
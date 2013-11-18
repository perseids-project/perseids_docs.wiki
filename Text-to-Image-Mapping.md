# Workflows

## Mapping Inscription Text to Coordinates on an Image of the Inscription

1. User selects a inscription text to edit or transcribe from scratch
2. The edit view gives user the ability to see and highlight regions of interest on one or more images of the inscription while editing the text
3. User highlights a region of interest and inserts the cite urn include the coordinates for that region into the facs element of an xml element containing the transcribed text
4. Preview display displays text and image(s) and uses the image cite urns in the facs attributes to drive a display which focuses on the image coordinates on mouseover or other user selection of the text
    * Ultimately something like this preview display should also be available as a dissemination of a mini digital edition
5. Upon commit of the publication, the inline facs annotations are transformed to standoff annotations serialized in OAC JSON-LD.
    * Note this aspect of the workflow is still a bit up in the air. The intent is to use the facs attribute to simplify the annotation/transcription process, but ideally we would support a parallel process of doing standoff annotations from the start. It may be better/simpler to just preserve them as a separate standoff annotation from the start, and just merge in them in at display/edit time.


# Design Vision

Use of the Image Citation Tool for mapping texts to coordinates on an image assumes:

1. that we can query a SPARQL endpoint for a list of image urns associated with the urn of the text being edited
2. that the image urns returned by that query are identifiers for images that have been preloaded in a CITE Image Service 
3. that an Image Citation Tool has been deployed and configured with the address of that CITE Image Service

This allows us to offer a controlled editing environment for those texts and images which are fully managed in the deployment environment.

However, since there are a plethora of resources that could be of use when working on a text and which are not under our control, there is utility in being able to generalize this functionality to allow end-users to query external end points for various types of resources related to the object they are editing.

Ultimately, I was thinking that I'd like to offer the user the ability to:

a) query the default resources

b) override the default query to specify an end point, query and display tool of their choice (although tool options may have some restrictions)

# Prototype Implementation
The prototype Text to Image Mapping functionality in SoSOL in the perseus_shibboleth branch is currently implement via the following components:

## perseus layout 
`(app/views/layouts/perseus.haml)`
* includes the meta tags in html header of all pages which identify:
    * the location of a default Sparql Endpoint via `<meta name="SoSOL-Sparql-Endpoint" content="http://sosol.perseus.tufts.edu/fuseki/ds/query?query="/>`
    * the location of the Image Citation Tool `<meta name="Perseids-ICT-Url" content="http://perseids.org/tools/ict2/index.html?w=600&urn="`
 * includes the following javascript links in the html header of all pages:
    * jQuery (via google apis)
    * PerseidsLD (Linked Data) object library perseids-ld.js (local to the app in public/javascripts)
    * PerseidsTools object library perseids-tools.js (local to the app in public/javascripts)

## editxml view for epi_cts_identifiers 
`(app/views/epi_cts_identifiers/editxml)`

* includes a div with the id ict_tool_wrapper. This div has 2 embedded elements: 
    * a div with the id ict_tool and class perseidsld_query_obj_simple  and data- attributes for
        * a subject and verb to include in a simple sparql query (Subject is set to the urn of the object being edited, verb is a CIDOC CRM property http://www.cidoc-crm.org/cidoc-crm/P138i_has_representation)
        * the name of a formatter callback method for the results of the query (make_ICT_Link)
    * an iframe with the id ict_frame
* includes inline javascript which calls PerseidsLD.do_simple_query

## PerseidsLD javascript oject library 
`(public/javascripts/perseids-ld.js)`

the do_simple_query function looks iterates through objects on the page with the perseids_query_obj_simple class, and for each one , retrieves attributes which define what and where to issue a sparql query,and the name of a callback function to handle the results. 

The callback function name must match a pre-defined function in the PerseidsTools object.

The query uri end point is optional -if not specified the default defined for the page will be used - see perseus layout). It issues the query and executes the callback.

## PerseidsTools javascript oject library 
`(public/javascripts/perseids-tools.js)`

The make_ICT_link function uses the results of a sparql query to populate a select box for the image urns in the results, and an iframe to contain the Image Citation Tool focused on the selected image urn.

The do_facs_link function is a click handler on html elements with data-facs attributes (used in the epi cts preview display, which transforms TEI elements with @facs attributes to spans with data-facs attribute containing the contents of the TEI @facs element).  Changes the src attribute of an iframe with the id of ict_frame to one of
    * if value of the data-facs (i.e. @facs) attribute is a full URL  (i.e. starts with http) it is used as is 
    * if the value of the data-facs attribute is a cite urn, it is added to the url of the cite image service context_url path
        * cite_image_service context_url path is defined in tools.yml and put into the view by the controller

# Next steps for the prototype

* Move the locations of the default sparql endpoint and the image citation tool into config files and out of the perseus layout metadata. I have since created a tools.yaml config file and a Tools manager module (in the lib directory) to serve as the interface to it. I think we want to configure the location of the ICT tool here (i.e. in the same manner as I've done there for the treebank editor).  I have been planning setting up a parallel structure for services (i.e. services.yaml and Services manager module)  and I think that's where we might configure the access to the sparql end point.

* Improve the the preview display (i.e. navigating between text and annotations)

* Improve the display, particularly when a user can navigate between multiple images

* Decide on how and when we want to extract the annotations from the facs attribute and preserve them as stand-off markup  (i.e. do they get extracted everytime the xml is saved and re-inserted upon edit; only extracted when the xml files is committed,and merged upon creation of a new publication,or ...?). 
    * I think ideally we manage these annotations as separate objects in a CITE collection

* Expose the hidden query defaults in a form that allows the user to specify other endpoints and queries



## Journey of the Hero Workflow

The immediate goal with the [Journey of the Hero workflow](https://github.com/PerseusDL/perseids_docs/issues/212), from the disseminations perspective, is to prototype a dissemination process which takes data from Perseids and visualizes it as a micro-publication using GapVis.

The data will be sets of annotations using the OA data model preserved either as RDF/XML or JSON-LD. Presumably the latter, with each submitted set of annotations being preserved as one or more named graphs.  the exact details and examples are being worked out here: https://github.com/PerseusDL/GapVis-eids/tree/master/samples/data/perseids/joth

The GapVis publications will be centered around the text for an individual person entry in the Smiths dictionary.  Ideally we will be able to create both:
- a single publication for each student, displaying just their annotations
- a composite publication showing all of the annotations from the Journey of the Hero class
- a composite publication which also brings in the timeline annotations and student commentaries from previous classes (but this will require additional work on the already committed annotations).

We would like the text shown in the GapVis publications to consist of the entry for the main targeted person, as well as the entries for any related people as identified by the student annotations (and assuming they are also people identified in Smith)

A Social Network visualization linked the GapVis display would be nice to have, but is not an absolute requirement.

The minimum requirement for this workflow is to take a set of committed annotations from the Perseids git repo, which are expressed using a standard data model (RDF via JSON-LD) and Ontology (SNAP + LAWD + OA), and transform them as needed for ingest into GapVis. This processs should be automated and repeatable but does not have to be done in real-time.  I.e. we could have a scripted process which takes the annotations, transforms them, packages them up with an instance of the GapVis app, and creates an archive which can be deployed on a web server for publication.

If we have time, a nice to have option would be one which enables direct visualization as GapVis publication the annotations for a single publication directly from the review display in Perseids .  

However, in working on this, we should strive for this to be something that we can build on for the longer term vision.

## Longer Term Vision

The long term vision is to support automated dissemination functionality from Perseids, via the data management API.

Some user stories for this:

* as a user of Perseids I want take my work in progress on a single publication consisting of TEI XML and related annotations of various types and export it directly for display on the web as a digital edition with all of the data linked together and to external resources.

* as a user of Perseids I want take my work in progress on a set of my publications on Perseids (both work in progress and committed and approved) and export them directly for display on the web as a digital edition with all of the data linked together and to external resources.
 
* as a board member on Perseids I want to take sets of annotations and texts submitted for review and export them directly for display on the web as a digital edition with all of the data linked together and to external resources.

* as an administrator of Perseids I want to take sets of committed and approved annotations and texts, filtered by various criteria (creator, reviewer, target, text, etc. etc.) and export them as one or more digital editions with all of the data linked together and to external resources.
 
* as a user of Perseids, I would like to be able to select from a variety of existing 3rd party applications to visualize my annotations.  

* as a admin of Perseids, I would like to be able to select from a variety of existing 3rd party applications to publish data.

....
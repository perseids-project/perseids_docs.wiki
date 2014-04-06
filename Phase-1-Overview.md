September 2013 - Aug 2015

## High Level Use Cases 
* Classroom collaboration on digital edition
* Scholarly curation of text from ocr through publication
* Developing Dynamic Syllabi using Managed Resources

## Capabilities
* Academic Environment Integration
* Resource Discovery and Navigation
* Annotation Workflow
* Dissemination
* Expanded Coverage & Interoperability

## Use Case and Design Docs
* [Deployment Diagram](http://www.gliffy.com/go/publish/5577870)
* [Use Case/Capabilities Diagram](http://www.gliffy.com/go/publish/4261252)
* [Semantics and Provenance](Semantics-and-Provenance)
* [User Stories](User-Stories)

## Pilots
* [Tufts Fall 2013 Mythology Class](http://sites.tufts.edu/perseids/projects/epifacs/greek-and-roman-mythology-class-fall-2013/)
* UNL Latin Treebanking Students
* Tufts Fall 2013 Sallust Treebanking Students
* [ULEI Fall 2013 Fragmentary Texts](http://sites.tufts.edu/perseids/projects/epifacs/courses/fragmentary-texts-fall-2013/)
* [ULEI Fall 2013 Treebanking](http://sites.tufts.edu/perseids/workflows/treebanking-workflows/)
* [Tufts Spring 2014 Medieval Latin Class](http://sites.tufts.edu/perseids/projects/epifacs/medieval-latin-january-2013/)
* [Bodin - Citizen Scholars Project](http://sites.tufts.edu/perseids/projects/bodin/bodin-project-workplan-spring-2014/)
* ULEI Spring 2014 Fragmentary Texts 
* [Fall 2014 UNL/LLT Treebanking Virtuous Circle Pilot](Latin-language-toolkit#classroom-annotation-workflow)

## User Feedback
[Perseids User Feedback](Perseids-User-Feedback)

## Workplans 
[Workplan Winter 2014](WorkplanWinter2014)

[Workplan Spring 2014](WorkplanSpring2014)

## Technical Deliverable Overview
### SoSOL Enhancements
*Deliverable* |*Status*
--- | ---
CTS URN versioning | 
[CITE URN support](Cite-Urn-Support) | implementation in progress (in perseus_shibboleth branch)
[Shibboleth Support](Shibboleth-Support) | Authentication/AttributeQuery requests implemented (in perseus_shibboleth branch)
[External Services Module](External-Services-Module) | started
[Data Management Module](Data-Management-Module) | started
[Text To Image Mapping](Text-to-Image-Mapping) | prototype
Performance/scalability |
[Alpheios Editor integration](Alpheios-Integration) | started
[Latin Language Toolkit](Latin-Language-Toolkit) | Started
Catalog interface integration | 
hOCR support |
CoPhiProofreader integration |
Data import/external annotation targets |
GERTRUDE/eTraces integration |
[ePortfolio](ePortfolio-Requirements)/[Dynamic Syllabus](Dynamic-Syllabus) Module | prototyping
Text analysis service integration | 
[Prototype: SAM](SAM-Prototype) |
[Prototype: role based access](IAM-Prototype) |

### Annotation Service Enhancements
*Deliverable* | *Status*
--- | ---
Tokenization Configuration |
auto-identify language and mimetype for template |
template for production of plain text for annotation (without segmentation/tokenization logic applied |
sentence segmentation and tokenization fixes (e.g. see https://github.com/PerseusDL/perseids_treebanking/issues/1) |  
### Morphology Service Enhancements
*Deliverable* | *Status*
--- | ---
application of frequency data to order of analyses |
use lexical entity uris for Latin |

### Perseus Catalog Enhancements
*Deliverable* | *Status*
--- | ---
Integration with SoSOL | 

### Perseus 4 Enhancements
*Deliverable* | *Status*
--- | ---
[Display linked Annotations](P4-Linked-Annotations) | started
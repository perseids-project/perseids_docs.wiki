As of 2015-11-25

Install instructions are in the [pseudo setup script](https://github.com/perseids-project/perseids_docs/blob/master/aws/ec2/morphology.setup.sh)

Much in the install script may seem nonsensical and is due to the fact that this is legacy code that has really reached its end of life.

The Morphology Service was written under funding provided by Project Bamboo, and we were asked to build something that would work on the OSGI-based Bamboo Services Platform (BSP) that was deployed under Apache Service Mix (now FUSE ESB from RedHat).  Had Project Bamboo been fully realized, there would have been much benefit in having a service that operated on this platform, as it could have taken advantage of a whole host of other services including those for IAM, resultset caching, notification, workflow orchestration, and so-on.  I strove to keep the Morphology Service code as independent as possible from the BSP and some of the complexity of the install is a result of that.  (Separating the Morphology Service from the BSP is not an unachievable goal, but it would require an investment of time. More on this a little further on.)

## Components

### Morphology Service

The Morphology Service provides a wrapper around and a common interface to morphology engines. These engines could be native to the service, osgi components, or accessible as web services called by the Morphology Service.  We have used only the latter approach, and it is currently configured with 3 "remote" engines, described here: http://services.perseids.org/bsp/morphologyservice/engine

A configuration file tells the morphology service where it can find the engines. You can find this config file here: http://svn.code.sf.net/p/projectbamboo/code/platform-services/morphology-service/trunk/morphology-service/service/src/main/resources/META-INF/spring/beans.xml

In our current install (as as reflected in the above-referenced config file), the Morphology Service is configured to call morpheus engines for Greek and Latin running on the same server at itself and a buckwalter engine for Arabic running on the alpheios.net server.

The Morpheus Service API requires that all engine output be presented according to the Alpheios lexicon schema. This can be done either in the engine itself, or in the the Morphology Service wrapper code.

The Morphology Service API is documented here: https://wikihub.berkeley.edu/display/pbamboo/Morphological+Analysis+Service+Contract+Description+-+v1.1.1

The Morphology Service also does other things, like calling on external services to map lemmas to lexical entity URIs, converting from betacode-to-unicode and back, retrieving documents to parse rather than just text, etc.  If you want to know more about this, you can look at the docs and the code.

### Morpheus Engines (Greek and Latin)

The Alpheios build of Morpheus (https://github.com/alpheios-project/morpheus) provides a version of morpheus that outputs its results according to the Alpheios lexicon schema.  Rather than rewriting this mapping in the Morphology Service,  I just used the Alpheios build of morpheus.  The Greek stemlibs can be built from either the Alpheios version of the source, or the Perseus version.  (Someday I might get around to trying to merge the Alpheios changes to the stemlibs).  The Latin stemlibs are only available from the Perseus version of the source. The process of building the stemlibs is described in the setup pseudoscript.

### Morpheus Wrapper (Greek and Latin)

Morpheus is a command line program.  We need it to present itself as a web service to the Morphology Service.  We used the Alpheios mod_perl wrapper for this: https://github.com/PerseusDL/morpheus-wrapper. This just allows Apache to proxy calls to morpheus itself and present it as a web service.

### Buckwalter Engine and Wrapper (Arabic)

Alpheios bought a license to Buckwalter 2, and created a mapping of the Buckwalter output to the Alpheios lexicon schema, using the same mod_perl wrapper approach as we used to call Morpheus, but in this case the mapping to the lexicon schema is in the wrapper itself.  The wrapper code is freely available (https://github.com/alpheios-project/bama2-wrapper) but Alpheios does not have the right to redistribute the Buckwalter 2 libraries, so in order for the Morphology Service to make use of it, it calls the web service wrapper that is hosted on the alpheios.net site.

### BSP and Service Mix

The BSP provides the RESTful functionality to the Morphology Service via the use of Apache Camel. It also provides other services which are not heavily in use by Perseids or Perseus currently, although it's possible that other consumers of the service are using them.   Notification and support for Asynchronous requests are the main ones that might be in use.

Service Mix is the web application container that serves the BSP (and hence the Morphology Service)

## Future plans

Going forward, I think it extremely unlikely that I will do any further development on this code base. The benefit of having a clearly documented API (as we do have for the Morphology Service) means that we can change the implementation of the service under the covers and none of the consumers have to be affected.  However, rewriting the morphology service is not in scope for the current phase of Perseids, so I probably will not be able to do it myself at least not in the next two years. The Roshan team are currently writing a Flask wrapper for the Persian morphology engines. I may see if I can adapt that quickly for Morpheus but also know that there will soon be (and are already) other alternatives to Morpheus that ought to be considered.  
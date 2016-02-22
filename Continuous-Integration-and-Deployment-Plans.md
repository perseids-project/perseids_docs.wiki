
## General Strategy

1. We will install Jenkins on a build server to provide a single point from which to manage the scripts and UI for initiating deployments.
1. We will primarily support Capistrano and Fabfile for deployments. Any applications which don't use one of these  will need to be setup for one accordingly. We will probably stick with Capistrano for ruby based apps and Fabfile for python ones.  For anything that isn't Ruby or Python will go with whatever is easiest to do. In some cases, where rollback isn't critical, a simple shell script may suffice.
1. The Jenkins environment will be primarily for managing the deployments and not CI testing
1. For CI testing we will continue to rely on Travis.

## Priority Order

The order in which I would like to tackle the deployment setup on Jenkins is as follows. It takes into account a variety of factors, including importance of the application and amount of effort required to do the currently deployment, ad the amount of effort required to automate deployment.

- [ ] [Arethusa Configs](https://github.com/perseids-project/perseids_docs/issues/339) minimal Ruby-based build. Compiles JSON files which are deployed under Apache. Will use Capistrano because we want a rollback setup.  Has a dependency on arethusa-cli gem which I'd like to eliminate eventually but we can keep until we address this when we fix the Arethusa build (see below)
- [ ] [Perseids Client Apps](https://github.com/perseids-project/perseids_docs/issues/343). Python flask app. has a complete fabfile already, so setup on Jenkins should be quite simple
- [ ] Arethusa (issue pending). Gruntfile build. JS + Ruby. Want to migrate from the current custom arethusa-cli deployment tool to capistrano
- [ ] [Sosol](https://github.com/perseids-project/perseids_docs/issues/277) Jruby deployed under Tomcat 6. Already has capistrano gem included, and a pseudo-scripted deploy to tomcat. Rollback is complicated so we may not support that. War file is huge so deployment probably has to be done on hosting server.
- [ ] [eXist for SoSOL + Alpheios](https://github.com/perseids-project/perseids_docs/blob/master/INSTALL.md#install-exist-db) - may use fabfile or else a custom script. legacy code.
- [ ] cite_mapper (issue pending) - Jruby deployed under tomcat. Will use capistrano or simple script. rollback not critical.
- [ ] sg_reader (issue pending) - Jruby, deployed under tomcat. Will use either capistrano or simple script. rollback not critical.
- [ ] llt (issue pending) - ruby, so will use capistrano. rollback not critical
- [ ] python morphology service (issue pending) - python so will use Fabfile. Rollback will be important.
- [ ] [bsp morphology service](https://github.com/perseids-project/perseids_docs/wiki/Morphology-Service-Setup) - legacy code, not sure what the best approach is.
- [ ] cts5 repository (issue pending) - will likely be python so Fabfile. Rollback may be important.
- [ ] cts texts (issue pending) - too many moving parts to develop plan yet
- [ ] nemo (issue pending) - too many moving parts to develop plan yet
- [ ] perseids annotation editor (issue pending) - html5 app. may be obsolete by the time we get to it.
- [ ] perseids publication prototypes - need to reorganize and make sense of this before deciding on a strategy.
- [ ] fuseki triple store and cite collections - too many moving parts to plan right now.
- [ ] [imgcollect and related tools](https://github.com/perseids-project/imgcollect_angular) - hope to be able to replace before we get here.

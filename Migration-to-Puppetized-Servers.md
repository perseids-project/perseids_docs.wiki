Notes on migrations to puppetized server setup.

## SoSOL

Prior to migration:
* Completed test plans on a staging server (See archived copies of trello cards with test plans at https://github.com/perseids-project/perseids_docs/blob/master/aws/migrations/puppetize-sosol-app.json and https://github.com/perseids-project/perseids_docs/blob/master/aws/migrations/puppetize-services-on-sosol-perseids-org.json)
* Documented [build procedure](https://github.com/PerseusDL/perseids-puppet/blob/master/doc/Build%20a%20new%20Sosol%20server.md)

Migration:
  * notified users (perseids-dev mailing list) 1 week in advance of anticipated downtime
  * added temporary firewall rules to try to prevent access by users while we were testing migration
  * Took a snapshot of the mySQL database
  * Followed [build procedure](https://github.com/PerseusDL/perseids-puppet/blob/master/doc/Build%20a%20new%20Sosol%20server.md)
  * Ran through a [post-deploy testing checklist](https://github.com/perseids-project/perseids_docs/blob/master/aws/migrations/sosol-puppet-pre-post-deploy-tasks.json)
  * Updated local ip for the new server in Puppet monitoring config
  * turned off the old server
  * notified users (perseids-dev mailing list) that downtime was complete, asked for them to keep an eye out for issues
  * Total downtime according to monitoring was about 30 minutes, but we probably could have done it in about half that time with practice

Issues Encountered:
  * temporary firewall rules prevented full testing of functionality, so we had to take them out before we were done testing. would be nice to have a better solution to this in the future.
  * Existing S3 backup folder needed to be renamed - Duplicity spotted that the source server had changed and refused to overwrite the old backup, which is good
  * Someone forgot to add the setting of the inodes to the server build procedure, and ran out of inodes when trying to test a restore of the data


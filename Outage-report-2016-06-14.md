## What happened?

John merged a Puppet branch into master which had some unexpected consequences, wiping out the Apache config on `www` and the symbolic link to the `arethusa-configs` app directory, and causing an outage on the Treebank, Perseids.org, and Arethusa sites.
	
The Arethusa site was down for about 30 minutes, the others for about seven minutes each.

## What were the business consequences?

No significant consequences, especially as the outage was during early hours, Eastern time. In fact, there were no accesses to Arethusa during this time.

## What was the resolution?

John restored the Apache config from backup on `www`. Bridget recreated the symbolic link to the `arethusa-configs` directory and other affected directories.

## What contributed to causing the problem?

* John tested the merge candidate branch on one or two servers, but not (as it happens) the one affected by the changes.

* The `www` role (defining the Puppet profiles included by the `www` server) had a profile (`arethusa_configs`) which had not been tested on the production server, and was not intended for application to the production server. It was mistakenly added during development of the `arethusa-configs` build code on the `build` branch.

* This profile included the `apache` module, which caused Puppet to overwrite the existing (manually configured) `apache2.conf` file with a generic copy from Puppet.

* This config file did not match the installed version of Apache, and thus contained directives which Apache refused to process.

* The profile also specified some attributes of the `/var/www/tools/arethusa-configs` directory; among them that it should be a directory. As the existing path was a symbolic link, Puppet replaced this with an empty directory, causing the app to stop working.

## What worsened the problem once it had happened?

* Nothing significant. We have monitoring checks for the affected services, so we were immediately notified of the problem.

## What, in retrospect, made the situation risky?

* Running Puppet automatically on servers which are not fully Puppetised is inherently risky (though convenient for admin purposes). Of course, Puppet could break things on fully Puppetised servers too, but then fixing them is merely a matter of rolling back to the previous commit (generally speaking).

* Developing Puppet manifests to replace existing manually-configured services, on the same branch that is applied to the existing servers, is also inherently risky. In theory, every change should be tested on every server before merging, but this would be a woefully fragile and error-prone state of affairs.

## How could similar problems be prevented in future?

* We could disable automatic Puppet runs on 'legacy' (that is to say, not fully Puppetised) servers, but that would make it difficult to roll out minor administrative changes (to SSH config, for example), and potentially risky when Puppet _is_ applied.

* A better solution might be to place the legacy servers on a `legacy` branch, which is not updated unless there is some specific change which needs to be applied to those servers.

* Active development can continue on the `master` branch without fear of accidentally causing changes on legacy servers which would be difficult to roll back.

* However, even with these safeguards, having a mix of automatic and manually-configured servers is always liable to lead to unforeseen problems, and this suggests that full Puppetisation of all production services should be a priority.
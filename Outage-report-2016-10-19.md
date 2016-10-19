

# What happened?

At about 15:00 GMT, Marie-Claire's Mythology class was using Nemo on cts.perseids.org to read and annotate Smith's Dictionary with Plokamos.  Nemo (the application answering at cts.perseids.org) experienced significant slowdown in response times.  

They were following this workflow: http://marie-clairebeaulieu.github.io/Plokamos%20annotations/AnnotationProcess.html

It's unclear still exactly which part or parts of the system were responsible for the slowdown, as there are a number of possible culprits.

When I received the notice, I logged on to a shell and top showed 4 python processes consuming resources.  I first bounced nginx, then gunicorn and nginx again.  Forgetting at first that the myth class was happening, the first potential culprit in my mind was the addition of ths cts-croala repository which I had added to the environment yesterday.  I took that out and flushed and preprocessed the cache, and by the time that was done, the system was happier again, but that could be completely coincidental.  I have not put it back it yet though.

[This diagram](https://www.gliffy.com/go/publish/11321223) shows the systems that would be involved in a successful interaction for the workflow being used by the Mythology class.

The lanes in Red show activity happening on the cts.perseids.org server.

Only cts.perseids.org had monitoring alerts during this time, so it seems reasonably safe to assume that the other systems involved were not overly burdened.

We can assume we had approximately 30 or more users initiating this workflow at the same time when the slowdown occured.

Given the nature of each request, the mostly likely culprit is the one identified as 5 in the diagram, as this one may have the highest in terms of processing overhead. This is the request which retrieves the list of citation references in the Smiths' dictionary and formats a table of contents.

However, there are some other strange things in the logs that would bear investigating.  Several of the Oauth requests from the OAuth client on cts.perseids.org to the OAuth server on sosol.perseids.org failed during this time.  It's unclear why they failed, as the only 2 reasons they should have failed would be that the access token had been revoked or it had expired.  From the logs on sosol, it appears that the failed requests were within the designated timeout (10 minutes) for the access tokens. It's possible that the users, getting slow response from cts.perseids.org, were clicking refresh causing some unexpected behavior between the two systems. This needs to be explored further, but it seems unlikely that it was the *cause* of the slowdown on cts.perseids.org.  The only way I could see this contributing to it is if the failures led nginx or gunicorn to not release threads.  But it seems more likely to me that the oauth failures are side effects of the overall slowdown of the system, and not the other way around.

Next steps would probably be to investigate the logs for any other suspicious errors, and then possibly to do some performance testing isolating the operations that were exercised during the workflow to see if we can isolate the one(s) that cause problems.

Logs from the time period can be found in the devops channel on slack
https://perseidsproject.slack.com/files/balmas/F2RHYQGAU/nginx.tgz
https://perseidsproject.slack.com/files/balmas/F2RHZKM4N/redis.log
https://perseidsproject.slack.com/files/balmas/F2RJG4Q6N/gunicorn.log
https://files.slack.com/files-pri/T08MYF0QM-F2RGGP7R9/download/sosol.tgz
Ongoing Notes from investigation


https://files.slack.com/files-pri/T08MYF0QM-F2RD41EUQ/screen_shot_2016-10-19_at_16.24.08.png
https://perseidsproject.slack.com/files/bitfield/F2RDK2XNV/-.yaml

oauth requests from cts to perseids were failing, originally thought this was due to timeouts, but the time of the requests in the log seem to refute that (the unauthorized requests seem to be coming in within the 10 minute time limit) 

the failed access_grant tokens don't have a revoked_at time set in the sosol oauth table, which means they were never successfully used to create an access token.

Other behavior noted by users was slowness retrieving the smiths' table of contents. not sure if/how this interacts with the login issue.
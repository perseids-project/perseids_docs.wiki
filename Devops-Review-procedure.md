## Current Status

1. Check current monitoring status: [Icinga Tactical Overview](http://monitor.perseids.org/)


### Uptime & Outages

1. Review Icinga [Key Services Availability Report](http://monitor.perseids.org/icinga/cgi-bin/avail.cgi?show_log_entries=&servicegroup=key&timeperiod=last31days&smon=3&sday=1&syear=2015&shour=0&smin=0&ssec=0&emon=3&eday=5&eyear=2015&ehour=24&emin=0&esec=0&rpttimeperiod=&assumeinitialstates=yes&assumestateretention=yes&assumestatesduringnotrunning=yes&includesoftstates=no&initialassumedhoststate=3&initialassumedservicestate=6&backtrack=4&content_type=html) for the past month. What was the overall average availability? Did any services fall below 99% availability? Can we take any action to make these services more reliable? 

1. Review recent critical alerts: [Icinga Alert History](http://monitor.perseids.org/icinga/cgi-bin/summary.cgi?report=1&displaytype=1&timeperiod=last31days&smon=3&sday=1&syear=2015&shour=0&smin=0&ssec=0&emon=3&eday=5&eyear=2015&ehour=24&emin=0&esec=0&hostgroup=all&servicegroup=all&host=all&alerttypes=3&statetypes=2&hoststates=7&servicestates=32&limit=0)

1. Have any outages occurred? (See [Outage reports](/perseids-project/perseids_docs/wiki/Outage-reports)) What lessons can we learn from them? Can we take any action to prevent similar outages in the future?  Have any outages occurred which were not detected by monitoring?

1. Have any new hosts or services been put in production which need monitoring?

### AWS resources

If this is the first review of the month, go over AWS resources and costs.

1. Review [EC2 instances](https://console.aws.amazon.com/ec2/v2/home?region=us-east-1#Instances:sort=instanceState). Are any running which are no longer needed? Stopped instances still incur storage charges, so can we terminate any stopped instances we no longer need?

1. Review [EBS volumes](https://console.aws.amazon.com/ec2/v2/home?region=us-east-1#Volumes:sort=attachment). Are there any unattached volumes which can be deleted (for example, those formerly attached to instances now terminated)?

1. Review the [AWS bill](https://console.aws.amazon.com/billing/home?region=us-east-1#/bill?year=2016&month=7) for the month just past. Is it significantly bigger than the preceding months? Why? What is the breakdown of costs?

### Codebase

1. Review [current Git branches](https://github.com/PerseusDL/perseids-puppet/branches/all) and delete any which are no longer needed. For those which remain, plan when to merge them.

1. Review codebase lint status with `rake lint` command.

1. Review [recent commits](https://github.com/PerseusDL/perseids-puppet/commits/master) and [network](https://github.com/PerseusDL/perseids-puppet/network).

## Current work

1. Review current cards on [Trello DevOps board](https://trello.com/b/5H6ogsnv/perseids-dev-ops).

1. Add any new cards required.

1. Does the 'In Progress' column represent a realistic workload? If not, move some things into the backlog.

1. Do the existing cards reflect our strategic goals? Is there a good balance between day-to-day operations work and 'important but not urgent' tasks?

1. Prioritise the backlog. Can we remove any cards from the backlog due to changed requirements or priorities?


## Future

1. Plan any scheduled work required.

1. Review **Trello > sidebar > Filter Cards > Due in the next month** cards.

1. Business news.

1. Tips and tricks.

1. Cocktail chatter.
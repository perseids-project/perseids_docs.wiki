[Features](https://github.com/perseids-project/perseids_docs/milestones/Review%20Workflow%20Rewrite)

Relevant Publication Controller Methods

- become_finalizer
- finalize_review
- finalize
- vote
- confirm_archive
- archive
- confirm_archive_all
- archive_all
- confirm_withdraw
- withdraw
- submit

Rails Review Engine

Current Models:
- Board
- Decree
- Vote
- Community
- Communities Member
- Communities Admin
- Boards User

New/Changed Models:
* own Event model?
 

New Mailers:
- 

Changed Jobs:
- TallyVotesJob


Engine Design Considerations
(Helpful Guide)(http://www.toptal.com/ruby-on-rails/rails-engines-in-the-wild-real-world-examples-of-rails-engines-in-action)
 - config publication class in engine or config engine methods in publication?
    - do we envision multiple types of publication classes eventually?
 - API?


# Proposed Design

We will break the Boards and Communities functionality up into 2 new engines:

* CommunitiesEngine
* BoardsEngine

## CommunitiesEngine

The CommunitiesEngine will have three main Community model types, all of which implement a base Community interface.

### Community Interface

Any community may be configured with the following attributes:

boolean isOpen (open means any one can submit to it, closed means the member list must be configured)
String publicationTerms text for publication terms. if defined, users must agree to these terms when submitting a publication.







### MasterCommunity
A master community is a final community. When a publication makes its way through all boards in this community, the publication must go back to the master repository and be recorded as committed by the original editor.

### EndUserCommunity

An end user community is one whose publications return to an editing state after completion of the board, under the ownership of a specified end user.

### PassthroughCommunity

A pass through community can be configured to pass its publications on to another workflow point upon completion of the community boards.  The passthrough may be to another community, or an external API endpoint.   


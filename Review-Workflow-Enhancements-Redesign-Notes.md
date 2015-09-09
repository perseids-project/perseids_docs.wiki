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
- own Event model?
- 

New Mailers:
- 

Changed Jobs:
- TallyVotesJob


Engine Design Considerations
(Helpful Guide)(http://www.toptal.com/ruby-on-rails/rails-engines-in-the-wild-real-world-examples-of-rails-engines-in-action)
 - config publication class in engine or config engine methods in publication?
    - do we envision multiple types of publication classes eventually?
 - API?
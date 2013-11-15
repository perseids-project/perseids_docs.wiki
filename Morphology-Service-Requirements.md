## Notes from 2013-Aug Meetings in Leipzig
more values for "status"
- i.e. reason for redirecting : verbal adjective, proper name, etc.


texts => tokenize => 
- feed unique tokens to morphology service
- possible results:
-- identification
-- failure 
--- parser error but is in inventory (parser fails to identify but is in inventory) [menidos - from scholia]
--- new vocabulary [ not in inventory, not parseable]
--- false positive

google-fusion stem table(s?) fed to build process:

properties:
-> ask Greg

processing status:
-proposed
-rejected
-approved
-built
-deployed
-owners
-dates


include in submission: either urn or lexical entity, or magic value

false positives:
- reject, and redirect
- redirect reason

morphology service changes to follow redirect
APIs:

->
submit
-- lexicalentityuri*
-- stem+
-- encoding* [default unicode]
-- stemproperty+ [ controlled vocabulary from existing tables ]
-- whoami
-- occurrence+ (attested) - full subreference urn with edition
-- notificationaddress

response:
-> lexical entity uri
-> uri of stem request
-> status

alternate: 
-- enter stems for rebuilding before submission
-- sandbox for morpheus stems per user
-- then submit

notifications sent: on status change

_________________________________________

Review Process
-- API to SoSOL
-- submit to sosol > board: marie-claire, neel, chris, greg [ social restriction on self-approval ]
   [ future feature request: enforcement of no self-approval ]
-- approval:
--> rebuild morpheus stems and deploy
--> notify submitter
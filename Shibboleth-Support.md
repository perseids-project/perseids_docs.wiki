See [README_FOR_SHIBBOLETH.md](https://github.com/sosol/sosol/blob/perseus_shibboleth/doc/README_FOR_SHIBBOLETH.md)
## TODO 

* document supported authentication and attribute query profiles
* add IdP logout on SoSOL signout
* incorporate ruby-saml changes into ruby-saml form and issue pull request
* update to latest ruby-saml code from fork with our fixes incorporated and pull in via gemfile rather than in vendor
    * initial testing with gem from fork produced an error reading the saml20 protocol schema. Needs further investigation
    * need also to look into canonix 1.1 dependency
    * need to add tests
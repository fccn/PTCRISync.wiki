PTCRISync aims to keep user profiles at the local system with corresponding ORCID profiles.

### What it needs
* Access to the ORCID [Member Api](https://orcid.org/organizations/integrators/API)
* The ability to convert research productions from/to the the ORCID schema (currently [2.0rc2](https://github.com/ORCID/ORCID-Source/tree/master/orcid-model/src/main/resources/record_2.0_rc2))
* A persistent local notion of "synchronized production", for productions that are to be kept up-to-date
* The ability to present notifications to the users to indicate newly found productions
* A fine control on the assignment of external unique identifiers (at least one id, no overlapping ids)

### What it can do
* Keep the selected local works up-to-date in the user's ORCID profile ([export works](Procedures#Export))
* Notify the user of new unique works found in the ORCID profile ([import works](Procedures#Import-Works))
* Notify the user of new external identifiers for know works found in the ORCID profile ([import updates](Procedures#Import-Updates))

### What it cannot do
* It cannot modify ORCID works created by the user or other sources
* Directly modify local works (follows a notification paradigm)
* Synchronize works without valid external identifiers
* Synchronize productions othar than works (yet)
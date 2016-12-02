PTCRISync architecture

## ORCID Member API and Data Model

## Requirements for CRIS services

## Group merging

The main conceptual difference between ORCID that typical CRIS services is that ORCID automatically groups productions that are considered the same into a single group. Two productions are considered the same if they share an external identifier, and this relation is transitive. In the ORCID web interface, the user is able to select which work of the group is preferred, which is the one that will be publicly displayed in the profile.

To synchronize CRIS profiles with ORCID profiles, ORCID work groups must be merged into single productions. Due to the central role of the external identifiers in ORCID and PTCRISync, the merging of a group performs as follows:

* collect every external identifier from every work that comprises the group
* collect the remainder meta-data from the work of the group selected as preferred by the user

## Quality criteria

Every PTCRISync procedure relies on a quality criteria over the productions that are to be synchronized, including for the remote ORCID works that are to be imported and for the local CRIS productions that are to be exported.

To promote the performance of the procedures, this criteria are defined solely over the work summaries returned by the ORCID API, and not over the full works (which would require additional calls to the API). 

To pass the quality criteria, a work must have:
* at least one external identifier assigned
* the title 
* the work type
* the publication year (unless the work is a _data set_ or _research technique_)

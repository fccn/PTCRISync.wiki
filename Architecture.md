PTCRISync architecture

## ORCID Member API and Data Model

## Requirements for CRIS services

## Quality Criteria

Every PTCRISync procedure relies on a quality criteria over the productions that are to be synchronized, including for the remote ORCID works that are to be imported and for the local CRIS productions that are to be exported.

To promote the performance of the procedures, this criteria are defined solely over the work summaries returned by the ORCID API, and not over the full works (which would require additional calls to the API). 

To pass the quality criteria, a work must have:
* at least one external identifier assigned
* the title 
* the work type
* the publication year (unless the work is a _data set_ or _research technique_)

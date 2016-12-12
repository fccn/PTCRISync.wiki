PTCRISync Architecture
==========

The main functionality of PTCRISync is to synchronized user profiles of interested services with the respective ORCID profiles, acting as a proxy between the two services. Thus, the parties involved in the process are:

* The ORCID service (see an [overview](ORCID-Overview) of relevant concepts)
* A CRIS service using PTCRISync (see the imposed [requirements](CRIS-Requirements)
* The PTCRISync library (see a [description](Synchronization-Procedures) of the synchronization procedures)
* The user, which acts directly on both the CRIS and ORCID profiles, and grants privileges to PTCRISync

## Overview
(_WIP_)

* Synchronizes at profile level
* Suggests updates to the local CRIS profile
* Updates remote ORCID works source by the CRIS
* Persistent notion of "synched"
* Run export . import


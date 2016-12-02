PTCRISync architecture

## Overview
(_WIP_)
* Synchronizes at profile level
* Suggests updates to the local CRIS profile
* Updates remote ORCID works source by the CRIS

## ORCID Member API and Data Model
(_WIP_)

## External identifiers and production matching

The main conceptual difference between ORCID that typical CRIS services is that ORCID assumes works that share external identifiers to represent the same production. PTCRISync builds on this notion _matching_ local CRIS productions with remote  ORCID works based solely on these unique external identifiers. The set of supported identifiers is the same as the one supported by [ORCID](https://members.orcid.org/api/supported-work-identifiers).

The PTCRISync [synchronization procedures](Procedures) rely on this matching both the identify remote ORCID works that need to be updated, to identify novel productions that need be imported or updates to the existing ones.

## Requirements for CRIS services
(_WIP_)
Typically, the profile of a user in a PTCRIS service consists of sets of different research activities, although this report is concerned only with research productions. It is also assumed that this profile contains the ORCID iD of the user. The data contained in each production also varies with the CRIS service. For the synchronization framework, a production is assumed to contain at least a key, an internal identifier that uniquely identifies it within a CRIS user profile; a (possibly empty) set of external identifiers; and a boolean field indicating whether it is selected to be exported to ORCID. A production may only be selected to be exported if it contains at least one external identifier (in order to follow the ORCID guidelines to avoid works without external identifiers), and if two productions share external identifiers, only one of them may be selected (due to the restriction on unique external identifiers from the same source). Maintaining these constraints may not be a trivial affair: for example, when adding a external identifier to a production two productions that previously shared no external identifiers may now share some. There are several valid alternatives for enforcing this constraint: for example, ask the user which of the productions should no longer be exported, or simply deselect all conflicting productions from being exported. A production will typically also contain varied additional meta-data such as its title, publication year, publication type, authors, etc.

As will be presented in the next section, the synchronization framework is semi-automatic and notification based. Thus, each service will be required to support two kinds of notifications in a user profile: creation notifications, to alert the user that a new production has been found in ORCID; and modification notifications, to alert the user that new external identifiers for an existing production have been found. The latter are particularly useful for propagating external identifiers between different PTCRIS services, in particular from open access repositories, that provide handles for research outputs, to academic CV management services, such as DeGóis. The notification mechanism relies on the keys of modification notifications to point to the production that is to be modified, while the keys of creation notifications are unique and must not overlap with those of the existing productions, as they result in new productions if accepted. Notifications have also a set of external identifiers, which must not be empty for modification notifications, since their goal is precisely to propagate newly found external identifiers. Additionally, a creation notification contains the meta-data associated with the new production. The shape of the meta-data supported by the PTCRIS service may not be the same as the one supported by ORCID and it may not be trivial to convert one format to the other. However, as will be shown below, the synchronization procedure is oblivious to the meta-data information and relies only on external identifiers to match research outputs. Thus, no specific conversion procedure from one format to the other will be imposed, leaving to each PTCRIS service the decision of how to do so, which should be clarified as precisely as possible. In this report, this is abstracted by assuming that the constructor of creation notifications takes into consideration an ORCID work from which the meta-data is extracted. If the notification system is to be used for other purposes in the PTCRIS service, this data model must be adapted accordingly.

In this report no specific implementation for PTCRIS services is imposed, as different services may wish to pursue different approaches. Thus, the synchronization procedures presented below take as input a user profile, and are not concerned with how it was obtained nor how it can be incorporated back to into the PTCRIS service database. Nonetheless, the PTCRIS services are assumed to at least implement the following methods over a profile: resetNotifications(), that deletes all existing notifications, addCreation(ids : Set(ExternalId), work : Work), that adds a creation notification with given set of external identifiers and meta-data extracted from a given ORCID work, and addModification(key : String,ids : Set(ExternalId)) that adds a modification notification for a given production (identified by its key) with a given set of external identifiers. Since the role of the synchronization framework is solely to manage the notifications in the user’s profile, the synchronizer is not allowed to modify the productions nor the selection of productions to be exported. The service is also assumed to implement a constructor newWork(ids : Set(ExternalId), production : Production) : Work to create a new ORCID work with a given set of external identifiers and with meta-data extracted from a given PTCRIS production.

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

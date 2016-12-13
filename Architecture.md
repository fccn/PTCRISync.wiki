PTCRISync Architecture
==========

The main functionality of PTCRISync is to synchronized user profiles of interested services with the respective ORCID profiles, acting as a proxy between the two services. Thus, the parties involved in the process are:

* The ORCID service (see an [overview](ORCID-Overview) of relevant concepts)
* A CRIS service using PTCRISync (see the imposed [requirements](CRIS-Requirements)
* The PTCRISync library (see a [description](Procedures) of the synchronization procedures)
* A CRIS interface implementing PTCRISync (see a recommended [interface](Interface))
* The user, which acts directly on both the CRIS and ORCID profiles, and grants privileges to PTCRISync

To encapsulate the communication with ORCID, PTCRISync relies on an third-party [ORCID client]().

<div style="text-align:center">
<img src="screens/arch.png" width="350">
</div>

PTCRISync is a stateless library of [synchronization procedures](Procedures) that connects with both the ORCID and the CRIS services. To facilitate integration, communication with PTCRISync is always performed according to the [ORCID data model](ORCID-Overview). The user manages the behavior of the PTCRISync library through the CRIS interface, that should support certain [functionalities](Interface) in order to be compatible with PTCRISync. The CRIS backend itself should support the [paradigm](CRIS-Requirements) over which PTCRISync is build.

In particular, there are two main functionalities that the CRIS service adopting PTCRISync must follow:
* It must employ, and allow the user to manage, a _persistent_ list of productions that are being _actively synchronized_. This means that when a user selects a production to be synchronized, this is not a one-time action, but rather a decision that will be preserved by the CRIS which will keep it up-to-date in the background.
* It must support a _notification_ paradigm as the synchronization procedures do not act directly on the local data of the CRIS, but rather suggests modifications. These may either suggest the creation of the productions, or the update or existing productions; both notifications should be handled in a suitable way. 
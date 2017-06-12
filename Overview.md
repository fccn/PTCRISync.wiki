# PTCRISync Overview

[PTCRIS](http://ptcris.pt) (_Portuguese Current Research Information System_) is a program, officially initiated in May 2014, which aims to ensure the creation and sustained development of a national integrated information ecosystem, to support research management according to the best international standards and practices. One of PTCRIS' goals is to reduce the burden of research output management, by adopting an "input once, re-use often" principle. 

PTCRISync is a synchronization framework developed in this context, that relies on [ORCID](http://orcid.org/) - a community-based service that aims to provide a registry of unique researcher identifiers (an ORCID iD) and a method of linking research outputs to these identifiers, based on data collected from external sources - as a central hub for information exchange between the various national systems (including CV management systems such as DeGóis, open access repositories such as RCAAP or SARI, and local CRIS systems) and international systems (WoK, Scopus, Datacite, etc), that shall enable researchers (or managers) to register once a given research output at one of the interconnected national systems, and automatically propagate that output to the remaining ones, thus ensuring global consistency of the stored information. 

The main challenge in the design of this framework stems from fundamental differences between the data model of ORCID and that of most CRIS services. The specified synchronization framework operates at the user profile level, that is, it synchronizes user profiles from different CRIS services with the corresponding user profile from ORCID. The effective synchronization procedures are designed to keep the user profiles at ORCID and CRIS synchronized according to well-defined consistency constraints, and satisfy several "well-behavedness" properties, such as correctness or stability. A user interface to act as a front-end for these synchronization procedures is also proposed by PTCRISync.

### What it needs
* Access to the ORCID [Member API](https://orcid.org/organizations/integrators/API)
* The ability to convert research productions from/to the ORCID schema (currently [2.0](https://github.com/ORCID/ORCID-Source/tree/master/orcid-model/src/main/resources/record_2.0))
* A persistent local notion of ["synchronized production"](Architecture), for productions that are to be actively kept up-to-date
* The ability to present [notifications](Architecture) to the users to indicate newly found productions
* A fine control on the assignment of [external unique identifiers](CRIS-Requirements#data-model) to local productions

### What it can do
* Keep the selected local works up-to-date in the user's ORCID profile ([export works](Export-Works))
* Notify the user of new unique works found in the ORCID profile ([import works](Import-Works))
* Notify the user of new meta-data for known works found in the ORCID profile ([import updates](Import-Updates))
* Group similar works according to parameterizable criteria ([group works](Group-Works))

### What it cannot do
* It cannot modify ORCID works created by the user or other sources
* Directly modify local works (follows a notification paradigm)
* Synchronize works without valid external identifiers
* Synchronize research activities other than productions/works (WIP)

### Who should use it
PTCRISync should be used by CRIS service managers and developers who wish to reduce the burden of research output management involving the synchronization of several platforms and systems. It can also be used by services that wish to keep their research outputs actively and incrementally synchronized with ORCID.

### Where to start
* The [architecture](Architecture) of PTCRISync
* An overview of relevant [ORCID](ORCID-Overview) concepts and [requirements](CRIS-Requirements) for adopting CRIS services
* The actual [synchronization procedures](Procedures)
* A [suggested interface](Interface) to deploy the synchronization procedures
* Synchronization [scenarios](Scenarios) to clarify the procedures' behavior and can used as test cases for implementations.

### Further reading
* A divulgation [post](http://orcid.org/blog/2017/05/30/collect-connect-sync-ptcris-synchronization-framework) for the framework at ORCID
* Technical [documentation](http://haslab.github.io/PTCRISync/)
* The [published description](https://f1000research.com/articles/4-181/) of the PTCRIS framework
* The [methodology](Methodology) followed in the development of PTCRISync
* The formalization of the synchronization procedures (latest version [0.4.3](tech/ptcris_v0_4_3.als))
* The technical report, superseded by this wiki (latest version [0.4.3](tech/report_v0_4_3.pdf))
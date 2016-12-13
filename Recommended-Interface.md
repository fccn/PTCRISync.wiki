User Interface
============

The PTCRISync framework recommends an interface that matches the functionalities of the underlying synchronization procedures. The main characteristics are:

* The ability to connect/disconnect a user profile with an ORCID iD
* The ability to persistently set a production as  "synchronized"
* The ability to present notifications to the user

## Recommended interface

The interface recommended by PTCRISync handles the synchronization of the profile with ORCID through a "Synchronization" menu, with three panes:
* A "to synchronize" pane, that presents productions that can be potentially synchronized
* An "alert" pane, which presents productions that cannot be synchronized due to lack of quality
* A "synchronized" pane, presenting information about productions that are already synchronized

This synchronization menu must be disable until the profile is connected with the ORCID iD of the user.
![](screens/01.png)

The front end must implement a mechanism to obtain the _access token_ for a particular user, which requires a _landing page_ to retrieve the _authorization code_ to request the token to ORCID. The PTCRISync library provides methods to support this process.

![](screens/02.png)

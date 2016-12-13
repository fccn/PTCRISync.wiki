User Interface
============

The PTCRISync framework recommends an interface that matches the functionalities of the underlying synchronization procedures. The main characteristics are:

* The ability to connect/disconnect a user profile with an ORCID iD
* The ability to persistently set a production as  "synchronized"
* The ability to present notifications to the user

## Recommended interface

The interface recommended by PTCRISync regards two main pages accessible to the user:
* A "Productions" page, where the local CRIS productions are presents, as well as their synchronization status
* A "Synchronization" page, to handle the synchronization of the profile with ORCID

The latter is expected to present three panes:
* A "to synchronize" pane, that presents productions that can be potentially synchronized
* An "alert" pane, which presents productions that cannot be synchronized due to lack of quality
* A "synchronized" pane, presenting information about productions that are already synchronized

### Connecting with ORCID

The figure below presents the "Synchronization" page, with a single production. The synchronization menu (top left) must be disabled until the profile is connected with the ORCID iD of the user.
![](screens/01.png)

The user should be able to connect/disconnect the profile with an ORCID iD.
![](screens/03.png)

The front end must implement a mechanism to obtain the _access token_ for a particular user, which requires a _landing page_ to retrieve the _authorization code_ to request the token to ORCID. The PTCRISync library [provides methods]() to support this process.
![](screens/02.png)

### Synchronizing

Once the profile is connected to an ORCID iD, the "Synchronization" menu is enabled. Moreover, it also presents a notification on the number of possible productions to be synchronized. This implements the [import counter](Import-Counter) procedure.

![](screens/04.png)

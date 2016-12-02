Synchronization procedures.
==========

## export ([javadoc](http://haslab.github.io/PTCRISync/pt/ptcris/PTCRISync.html#export-pt.ptcris.ORCIDClient-java.util.List-pt.ptcris.handlers.ProgressHandler-))

Exports a list of local CRIS productions to an ORCID profile. This procedure essentially manages the works in the ORCID profile that are sourced by the CRIS.

The procedure detects every CRIS sourced work in the ORCID profile that matches any local work that is being exported; if there is no matching local work, the ORCID work is deleted from the profile. Otherwise it will be updated with the meta-data of one of the matching local works. Finally, for local works without any matching ORCID work new ORCID works are created. The matching is performed by detecting shared external ids.

Export has two modes of execution: in regular mode in, the ORCID works are only updated if the meta-data is not up-to-date; in forced mode works are always updated. Currently, the title, publication year and type are considered when testing whether works are up-to-date.

The update stage is two-phased in order to avoid potential conflicts: the first phase removes external identifiers that are obsolete from the CRIS sourced works, so that there are no conflicts with the new ones inserted in the second phase.

### Requires

* The procedure expects the CRIS service to provide the local works in the ORCID schema, in particular encoding productions as works. Thus, the meta-data of the CRIS sourced works in the ORCID profile is exactly that of the provided local productions that are to be exported. 

* The put-code of these local productions is expected to be used as local key identifiers, since these are disregarded during the update of the ORCID profile (new works are assigned fresh put-codes and updated works use the put-code of the existing ORCID work).

* The provided local works must pass a quality criteria to be kept synchronized in ORCID. Currently, this forces the existence of external identifiers, the title, publication year and publication type.

### Ensures

* The procedure reports the status for each of the input local works, identifying them by the provided local put-code, including the ORCID error if the process failed. These are defined [here](http://haslab.github.io/PTCRISync/pt/ptcris/PTCRISyncResult.html).

* If every work is exported successfully, the procedure guarantees that the set of works in the ORCID profile sourced by the CRIS is exactly that which was passed to the procedure.

### Performance

This procedure performs a single `GET` call to the API to obtain the work summaries and `PUT` or `POST` calls for each of the local input works. Additionally, `DELETE` calls can also be performed to remove spurious works. The procedure only fails if the initial `GET` fails, otherwise individual failures are reported in the output mapping. No asynchronous workers are used.

## import works

Discovers new valid works in an ORCID profile given a set of known local CRIS productions. Creates creation notifications for each work group at ORCID (merged into as a single work by the {@link ORCIDHelper helper}) without matching local productions (i.e., those without shared {@link ExternalIdentifier external identifiers}). To import updates for works with shared external identifiers {@link #importUpdates(ORCIDClient, List, ProgressHandler)} should be used instead.

Currently, these creation notifications simply take the shape of ORCID works themselves (representing a merged work group). The group merging selects the meta-data of the preferred work and the external identifiers of the whole group (see {@link ORCIDHelper#groupToWork(WorkGroup)}). The selection of the meta-data from a group could be changed without affecting the correction of the procedure.

Since the put-code attribute is used as a local key of each work, it is null for these creation notifications (and not the put-code of the remote ORCID works that gave origin to it). Since only the external identifiers of the local productions are used to search for matches, the remainder meta-data of the input local works could be left null.

ORCID works without minimal quality are ignored by this procedure. Currently, the quality criteria forces the existence of external identifiers, the title, publication year and publication type (see {@link ORCIDHelper#hasMinimalQuality(Work)}). Works that do not match the criteria can be imported with {@link #importInvalid(ORCIDClient, List, ProgressHandler)}. Note that currently group merging simply collects the meta-data (other than the external identifiers) from the preferred work, which is used in the quality assessment.

This procedure performs a GET call to the API to obtain the summaries and an additional GET call for each work identified as valid. The procedure only fails if the initial GET fails. Asynchronous workers are used for getting the full works.

### Requires

### Ensures

### Performance

## import updates



### Requires

### Ensures

### Performance

## import invalid works

### Requires

### Ensures

### Performance
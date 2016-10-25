Synchronization procedures.
==========

## export

Exports a list of local CRIS productions to an ORCID profile. This procedure essentially manages the works in the ORCID profile that are sourced by the CRIS, both previously specified in the {@code client}.

The procedure detects every CRIS sourced work in the ORCID profile that matches any local work that is being exported; if there is no matching local work, the ORCID work is deleted from the profile. Otherwise it will be updated with the meta-data of one of the matching local works. Finally, for local works without any matching ORCID work new ORCID works are created. The matching is performed by detecting shared {@link ExternalIdentifier external identifiers} (see {@link ORCIDHelper#getExternalIdsDiff(WorkSummary, Collection)}).

Unless {@code forced}, the ORCID works are only updated if the meta-data is not up-to-date. Currently, the title, publication year and type are considered (see {@link ORCIDHelper#isUpToDate(Work, WorkSummary)}).

The update stage must be two-phased in order to avoid potential conflicts: the first phase removes external identifiers that are obsolete from the CRIS sourced works, so that there are no conflicts with the new ones inserted in the second phase.

### Requires

* The procedure expects the CRIS service to provide the local works in the ORCID schema, in particular encoding productions as {@link Work works}. Thus, the meta-data of the CRIS sourced works in the ORCID profile is exactly that of the provided local productions that are to be exported. The put-code of these local productions is however expected to be used as local key identifiers, since these are disregarded during the update of the ORCID profile (new works are assigned fresh put-codes and updated works use the put-code of the existing ORCID work).

* The provided local works must pass a quality criteria to be kept synchronized in ORCID. Currently, this forces the existence of external identifiers, the title, publication year and publication type (see {@link ORCIDHelper#hasMinimalQuality(Work)}).

### Ensures

* The procedure reports the status for each of the input local works, identifying them by the provided local put-code, including the ORCID error if the process failed. See {@link PTCRISyncResult} for the codes.

### Performance

This procedure performs a single GET call to the API to obtain the summaries and PUT or POST calls for each of the local input works. Additionally, DELETE calls can also be performed. The procedure only fails if the initial GET fails, otherwise individual failures are reported in the output. No asynchronous workers are used.

## import works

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
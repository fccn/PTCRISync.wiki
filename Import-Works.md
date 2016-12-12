import works
===============
 
([_javadoc_](http://haslab.github.io/PTCRISync/pt/ptcris/PTCRISync.html#importWorks-pt.ptcris.ORCIDClient-java.util.List-pt.ptcris.handlers.ProgressHandler-))

Discovers new valid works in an ORCID profile given a set of known CRIS productions. Each returned work results from a work group at ORCID (merged into as a single work) whose external identifiers do no match any local productions. To import updates for works with shared external identifiers the [_import updates_](#import-updates) procedure should be used instead.

The group merging collects the meta-data of the work of the group selected as preferred by the user and the external identifiers of the whole group. The selection of the meta-data from a group could be changed without affecting the correction of the procedure.

ORCID works that do not pass the PTCRISync [quality criteria](Architecture#quality-criteria) are ignored by this procedure. Works that do not match the criteria can be retrieved with the [_import invalid_](#import-invalid) procedure. Note that currently group merging simply collects the meta-data (other than the external identifiers) from the preferred work, which is used in the quality assessment.

### Requires

* The procedure expects the CRIS service to provide the local productions in the ORCID schema, in particular encoding productions as works. Since only the external identifiers of the local productions are used to search for ORCID matches, the remainder meta-data of the input local productions could be left null.

* The put-code of these local productions is expected to be used as local key identifiers, but these are actually disregarded by this procedure since the newly found works will not refer to any of the existing local productions.

### Ensures

* The procedure returns every work group, merged as a single group, whose external identifiers do not match any of the input local productions.

* The merging algorithm collects the external identifiers of every grouped work, and the meta-data of the work of that group selected as preferred by the user.

* Only works that pass the PTCRISync [quality criteria](Architecture#quality-criteria) are returned by the procedure.

* Since the put-code attribute is used as a local key of each work, it is null for the returned works (and not the put-code of the remote ORCID works that gave origin to it). 

### Performance

This procedure performs a `GET` call to the API to obtain the summaries and an additional `GET` call for each work identified as valid. The procedure only fails if the initial `GET` fails. Asynchronous workers are used for getting the full works.
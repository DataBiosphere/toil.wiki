The following items should be added to the changelog for the next Toil release, at which point the list should be cleared. Add new items at the bottom:

# Version 9.7 Draft

## Changelog

### Highlighted Features Added
* Toil no longer crashes when submitting jobs to Grid Engine, Torque or LSF (#5577)
* The file job store no longer kills the workflow with "Stats and logging thread has quit" if its stats/inbox directory is deleted out from under it, as a scratch filesystem purge can do. (#5679)

### Breaking Changes

### CWL
 * a step reading a `cwltool:Loop` step's output now runs after the loop's last iteration instead of failing on an unresolved promise. (#5671)
 * MPI test: only use standard library Python modules. (#5681)
 * a tool given an empty Directory literal as input runs again, instead of failing with KeyError: 'listing'. (#5693)
 * Upgraded cwltool to 3.3.20261106131234, fixing 3 CWL v1.3.0-dev1 conformance tests. (#5700)

### WDL

### Kubernetes

 * Toil now accepts `kubernetes.client.exceptions.ServiceException` as indicating the metrics service is not available

### Dependencies
 * Toil now requires Python 3.11 or newer, and the `mesos` extra no longer installs `pymesos` (#5626)


### Misc
 * Toil can no longer have undefined pytest markers in its testing system (#5674)
 * More test fixes that enable more of the Toil tests to be run as part of the Debian packaging (#5678)
 * Toil now prints `log_to_leader` messages sorted and timestamped by creation time, within a batch (#5656)
 * Many typos fixed; `codespell` will now be used to prevent future typos (#5677)
 * Toil contributing docs now cover linting and focus on testing changed code. (#5572)
 * AWS: Fix test collection when optional CWL dependencies are not installed (#5738)
 * Tolerate S3-compatible object stores that do not implement bucket tagging, public access block, ownership controls, or bucket encryption configuration (#5723)
 * Jobs are no longer chained into their predecessor's allocation when their accelerator requirements differ. (#5740)
 * Add script to clean up quay.io. (#3772)
 * Enable importing more tests without requiring optional dependencies (#5684)
 * Avoid using deprecated functions names ourselves (#5684)

Thank you to our contributors: 
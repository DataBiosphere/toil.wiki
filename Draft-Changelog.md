The following items should be added to the changelog for the next Toil release, at which point the list should be cleared. Add new items at the bottom:

# Version 6.0.0 Draft

## Changelog

### Highlighted Features Added
* Add a `--caching` option which explicitly states whether to use caching with a workflow. Uses a default value depending on whether or not we are using the file job store if not specified. (#4218)


### Breaking Changes

### CWL

### Kubernetes
 * Kubernetes batch system: Delete jobs individually when batch delete fails (#3403)

### Dependencies

* Require htcondor 10 exactly (#4315)

### Misc

* Code updated to be more idiomatic for Python3.7 (#4295)

_Bug Fixes_

Thank you to our contributors: 


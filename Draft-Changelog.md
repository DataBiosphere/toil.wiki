The following items should be added to the changelog for the next Toil release, at which point the list should be cleared. Add new items at the bottom:

# Version 6.0.0 Draft

## Changelog

### Highlighted Features Added

### Breaking Changes

### CWL

### Kubernetes

### Dependencies

### Misc
 * Toil batch system ID numbers for issued jobs now start at 1. (#4482)

_Bug Fixes_
 * Toil should no longer crash when a delete wins a race against a load in `FileJobStore` (#4484)
 * Prevent local root jobs (such as WDLRootJob) from being run twice. (#4482)




Thank you to our contributors: 


The following items should be added to the changelog for the next Toil release, at which point the list should be cleared. Add new items at the bottom:

# Version 9.1 Draft

## Changelog

### Highlighted Features Added

### Breaking Changes

### CWL

### WDL

### Kubernetes

### Dependencies

### Misc

* Toil now has limited patience when registering with Mesos and will fail the workflow if Mesos never responds. (#5345)
* CI tests that sniff logs will no longer crash when a Toil job log containing `%` is logged (#5353)
* File staging tutorial script now runs from any location (#5305)


Thank you to our contributors: 


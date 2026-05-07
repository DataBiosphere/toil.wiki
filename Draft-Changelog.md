The following items should be added to the changelog for the next Toil release, at which point the list should be cleared. Add new items at the bottom:

# Version 9.5 Draft

## Changelog

### Highlighted Features Added
* Toil now organizes file store files using hints about e.g. workflow step names. (#5401)

### Breaking Changes

### CWL

### WDL

### Kubernetes

### Dependencies

### Misc
* CI no longer tests early workflow cancellation on Python before 3.14 (#5515, #5501)
* Retry on ENOLCK from NFS lockd in fcntl-based locks to handle flaky NFS mounts (#4846)

Thank you to our contributors: 


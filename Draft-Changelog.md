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

# Version 9.4 Draft

## Changelog

### Highlighted Features Added
* Toil now works on Slurm clusters that do not give users permission to view partition information (#5461)

### Breaking Changes

### CWL

### WDL

### Kubernetes

### Dependencies

### Misc
* Flatcar feed tests now handle more errors (#5467)
* Help for `--moveOutputs` is no longer backwards from what the option really does. (#5455)
* Toil now knows that it accepts Cromwell-style `Left`/`Right` pairs as WDL inputs. (#5286)
* `src/toil/test/wdl/wdltoil_test.py::TestWDLConformance::test_single_unit_test` test can be used to run any WDL unit test by setting environment variables. (#5476)
* Toil is now tested against a more current Cactus (#5480)
* Toil now enables server-side encryption with customer-provided keys (SSE-C) on job store AWS buckets, so it can use it (#5463)
* Toil server can no longer have workflows get stuck `CANCELING` for several seconds when canceled before they fully start. (#5448)
* Toil Docker container dependency mirrors are no longer hosted out of @adamnovak's `public_html` (#5495)

Thank you to our contributors: 


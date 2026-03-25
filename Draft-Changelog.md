The following items should be added to the changelog for the next Toil release, at which point the list should be cleared. Add new items at the bottom:

# Version 9.3 Draft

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

Thank you to our contributors: 


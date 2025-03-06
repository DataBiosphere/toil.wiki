The following items should be added to the changelog for the next Toil release, at which point the list should be cleared. Add new items at the bottom:

# Version 8.x Draft

## Changelog

### Highlighted Features Added

### Breaking Changes

### CWL

* Add caching to `toil-cwl-runner`. Use `--cachedir [dir]` to enable, and avoid rerunning previously cached jobs. (#4298)
* Add CWL badges to documentation (#5183)
* Improve error message when a file is not found in CWL (#5174)

### WDL

### Kubernetes

### Dependencies

### Misc

* Toil will no longer select GPU or high-priority Slurm partitions when it does not need to. (#5223)
* Allow handling unlimited number of jobs on Slurm (#5064)
* Add hack to automatically un-stick jobs that can be un-stuck by `lsof`. (#5214)



Thank you to our contributors: 


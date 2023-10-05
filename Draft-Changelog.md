The following items should be added to the changelog for the next Toil release, at which point the list should be cleared. Add new items at the bottom:

# Version 5.12.0 Draft

## Changelog

### Highlighted Features Added

* `toil-cwl-runner` now supports the `http://arvados.org/cwl#UsePreemptible` AKA `arv:UsePreemptible` hint for per-task preemptibility

### Breaking Changes

* Toil-managed Mesos clusters are now deprecated; users should migrate to Toil-managed Kubernetes clusters, possibly with Kubernetes-based autoscaling, instead. The default cluster type will change in a future version, but you can use `toil launch-cluster -T kubernetes` now to silence warnings. (#4354)

### CWL
* Upgraded cwltool to verstion 3.1.20230601100705 (#4500)

### WDL
* Giraffe WDL CI test can now run in the memory we actually have (#4540)
* Added WDL conformance tests for toil-wdl-runner to CI (#4508)
* WDL commands now see in-container paths for files but devirtualize to out-of-container paths (#4514, #4515)

### Kubernetes

### Dependencies

### Misc

* Grab AWS group policies associated with a user and add a unit test for collecting AWS permissions (#4485)
* Toil can now send the right accelerators to containers launched with `apiDockerCall()`. (#4486)
* Prevent certain tests from being run twice in CI (#4521)
* Tests: only request a single core


_Bug Fixes_
* Single machine batch system now works with GPUs again (#4503)
* Chained-to jobs which fail should no longer be deleted as orphans upon workflow restart (#4504)
* Toil should no longer see old versions of jobs return from the dead (#4562)
* CI now runs on local Gitlab runners, instead of runners in Kubernetes in AWS (#4571)
* Fix mypy from new boto types (#4576)



Thank you to our contributors: 


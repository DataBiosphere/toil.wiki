The following items should be added to the changelog for the next Toil release, at which point the list should be cleared. Add new items at the bottom:

# Version 5.12.0 Draft

## Changelog

### Highlighted Features Added

* `toil-cwl-runner` now supports the `http://arvados.org/cwl#UsePreemptible` AKA `arv:UsePreemptible` hint for per-task preemptibility
* `toil-cwl-runner` now passes the additional conformance tests in CWL 1.2.1 (by encoding/decoding URLs in internal Toil functions) (#4682)
* CWL workflows now have a `--reference-inputs` and WDL workflows a `--referenceInputs=True` option. (#4690)


* Added config file support (#4538)
    * Toil will now use configargparse in the place of argparse
    * Centralized CLI argument's defaults and environmental variables
    * Arguments that take a value have a camel case name
* Changes to tests, cwltoil, and wdltoil to use configpargparse (#4538)
* Added a `toil config` tool to generate a default config file (#4538)
    * Added a test to CI to test `toil config`'s functionality
* Toil now supports Python 3.11 (#4318)
   * Mesos batchsystem is not supported with Python3.11 and up
     * Separated mesos tests to run on 3.10
   * Updated some dependencies
* Toil no longer refuses to run CWL tasks whose outputs are too big for temp storage, if the file store is bypassed
* Use importlib instead of imp (#4318)
* Fix options folder not being a module (#4722)
* Update EC2 instances and EC2 update script (#4714)

### Breaking Changes

* Toil no longer supports Python 3.7 (#4642)
* Toil-managed Mesos clusters are now deprecated; users should migrate to Toil-managed Kubernetes clusters, possibly with Kubernetes-based autoscaling, instead. The default cluster type will change in a future version, but you can use `toil launch-cluster -T kubernetes` now to silence warnings. (#4354)
* Existing Toil workflows using argparse will no longer properly support environment variables. This can be fixed by using configargparse's `ArgumentParser()` or `Job.Runner.getDefaultArgumentParser()` (#4538)

### CWL
* Upgraded cwltool to verstion 3.1.20231114134824 (#4500) (#4685)

### WDL
* Giraffe WDL CI test can now run in the memory we actually have (#4540)
* Added WDL conformance tests for toil-wdl-runner to CI (#4508)
* WDL commands now see in-container paths for files but devirtualize to out-of-container paths (#4514, #4515)
* toil-wdl-runner will collect all task outputs when there is no output section in the workflow (#4596)

### Kubernetes

### Dependencies
* Toil now accepts all compatible released versions of `networkx` (#4450)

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
* More robust `nvidia-smi` check (#4611)
* Nonexistent `--batchLogsDir` will be created and should no longer break Slurm (#4633)
* Batch system tests now run again (#4648)



Thank you to our contributors: 


The following items should be added to the changelog for the next Toil release, at which point the list should be cleared. Add new items at the bottom:

# Version 9.6 Draft

## Changelog

### Highlighted Features Added

### Breaking Changes

### CWL

### WDL

### Kubernetes

### Dependencies

### Misc

Thank you to our contributors: 

# Version 9.5 Draft

## Changelog

### Highlighted Features Added
* Toil now organizes file store files using hints about e.g. workflow step names. (#5401)
* Added support for separate Slurm QOS configuration for CPU and GPU jobs so workflow nodes can use the appropriate QOS based on their resource requirements (#5513)
* When using the GCE provisioner, Toil will now emit deprecation warnings to notify users that the GCE provisioner will be removed in a future release. Users should migrate to Kubernetes-based autoscaling. (#5506)

Resolves https://github.com/DataBiosphere/toil/issues/5506

### Breaking Changes

### CWL

### WDL

### Kubernetes
* Toil test runs will no longer crash if Kubernetes is configured but the cluster credentials don't work (#5505)
* Kubernetes batch system will no longer log a method instead of a job count (#5525)

### Dependencies

### Misc
* Retry on ENOLCK from NFS lockd in fcntl-based locks to handle flaky NFS mounts (#4846)
* Toil now records TRS IDs immediately and can publish metrics even when a workflow can't start. (#5319)
* Toil no longer warns about jobs using more CPU than requested when the overage is unimportant (#5478)
* Toil appliance builds no longer upgrade installed packages, to avoid a crash when upgrading libc under ARM emulation (#5522)
* Fix inaccessible job store errors for grid batch systems (Slurm, LSF, etc.) (#5007)
* Toil will no longer throw away workflow output when finishing a workflow that managed to start with both in-workflow autoscaling and a non-scalable batch system. (#5380)
* Toil will now catch and prohibit starting a workflow with in-workflow autoscaling and a non-scalable batch system. (#5380)
* CWL and WDL interpreters now set up fancy logging much earlier in startup (#5525)
* Configuration inconsistency problems will now be reported as error messages rather than stack traces (#5525)
* `toil launch-cluster` will no longer try and launch a cluster without a `--keyPairName`. (#5525)

Thank you to our contributors: 


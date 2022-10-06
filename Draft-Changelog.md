The following items should be added to the changelog for the next Toil release, at which point the list should be cleared. Add new items at the bottom:

# Version 6.0.0 Draft

## Changelog

### Highlighted Features Added

* Toil server now exposes workflow tasks via WES (#4046).
* Toil server now has a `--wes_dialect agc` option that will hide any tasks that don't have Amazon Batch job IDs, and put the IDs in the task names for those that do (#4047).

### Breaking Changes

### CWL
 * `schema-salad` is restricted to version 8.2 or below which can validate CWL version strings properly and not as files (#4168)
 * CWL job unit and display names have been changed to make more sense as task names, and management of them has been unified into a `CWLNamedJob`. (#4046/#4047)

### Kubernetes

### Dependencies

### Misc
 * Toil WES server now accepts requests that leave out workflow_params. (#4037)
 * The `MessageBus` has been expanded to use `pypubsub`, and now has `MessageInbox` and `MessageOutbox` objects to represent connections to it. (#4046/#4047)
 * `ToilMetrics` now rides on the `MessageBus` rails. (#4046/#4047)
 * Toil workflows now have a `--writeMessages` option, which takes a file to which a line-oriented stream of `MessageBus` messages will be written. Reading this file will allow you to recover the current state of the workflow. (#4046/#4047)
 * Add code for warning check to be used when launching cluster with AWS. (#3514)
 * Use a CI prebake image for gitlab testing. (#4185)
 * Toil clusters now have `/var/tmp` as the default temporary directory, since they often make large temporary files (#4148)
 * Adds basic testing for slurm using a slurm docker cluster by running sample workflows. (#3856)
 * Add message bus documentation (#4239)

_Bug Fixes_
 * Only use `/var/run/user` if XDG tells us we have it in our session. Otherwise we will try other places, including `/run/lock/toil`. (#4170)


Thank you to our contributors: 


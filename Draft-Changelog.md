The following items should be added to the changelog for the next Toil release, at which point the list should be cleared. Add new items at the bottom:

# Version 9.7 Draft

## Changelog

### Highlighted Features Added

### Breaking Changes

### CWL

### WDL

### Kubernetes

### Dependencies

### Misc

# Version 9.6 Draft

## Changelog

### Highlighted Features Added

 * Runtimes for slurm jobs can now be set using `--defaultWalltime` (#3037, #5502)
 * Toil now supports `--doubleTime=True` flag for increasing the `walltime` of failing jobs (#5575)
 * Toil documentation now suggests `--defaultWalltime` instead of `--slurmTime` (#5576)
 * Added `--runDir`/`TOIL_RUN_DIR` to derive the job store, work dir, coordination dir, and container image cache locations under one directory. `--workDir`/`--coordinationDir` are now created automatically if missing. (#5516)
 * Toil should no longer crash due to "missing" files in the cache on nodes that have previously had the cache shut down. (#5084)

### Breaking Changes

### CWL

 * Time limits from CWL's `ToolTimeLimit` are used in slurm batch submissions (#3037, #5502)
 * Toil now supports the `cwltool:Loop` extension (#4227)
 * `toil-cwl-runner --stats` now records resource usage from Docker containers so `toil stats` can read it. (#5477)
 * CWL job error logs are now reported for failing jobs even if the job's standard error is captured to a file. (#2994)
 * Fix failing read of toildir in ValueFrom.eval_prep when `loadContents: true` (#5568)
 * Load only the concerned step input contents when `loadContents: true`  (#5568)
 * Support step input `loadContents: true` for File array (#5568)
 * Toil now checks CWL `when` conditionals on the leader before scheduling, so steps that evaluate false are never submitted to the real batch system. (#3990)
 * Pass mutable=True to readGlobalFile as appropriate (#5648)

### WDL
 * Ability to export files from WDL workflows after restart is now under test (#5247)
 * The WDL quickstart example now specifies a WDL version and is covered by a test. (#5534)
 * Upgraded MiniWDL to 1.15, improving WDL 1.2 compatibility (#5377)

### Kubernetes
 * Use better type stubs for Kubernetes (#5650)

### Dependencies
 * Toil now uses an old version of the multi-arch support container in its CI Docker builds to work around https://github.com/tonistiigi/binfmt/issues/298 (#5536)
 * Toil no longer uses the old version of the multi-arch support container because it causes compiler crashes for other projects on our CI (#5540)
 * Bump [actions/checkout](https://github.com/actions/checkout) from 6 to 7. (#5541)
 * Toil Docker container is now based on Ubuntu 26.04. (#5524)
 * Toil appliance container again includes the `rev` binary needed on the host to pass CWL conformance tests (#5548)
 * Toil now installs aventer-mesos debs individually instead of using the repo properly (#5586)

### Misc
 * Fixed comment spelling (#5530)
 * Fix lock-vs-unlink race in `safe_lock()` (#5537)
 * Log more about cache database state if files appear to be missing (#5084)
 * Toil docs for running CWL workflows now properly talk about `--writeLogs` and not `--logDir`. (#5538)
 * Toil now correctly accesses the database when complaining that files have gone missing from its cache (#5084).
 * Toil no longer deletes files uploaded with `writeGlobalFile` when a job finishes with the caching file store (#5562).
 * Toil CI tests will no longer fail because the encrypted byte we overwrite to test message authentication happened to have the value we overwrote it with. (#5521)
 * Make the PID status test wait on a controlled workflow instead of racing a short sort workflow. (#5232)
 * `edit_distance` package is now required only by tests that really need it (#5573)
 * Toil no longer crashes when restarting a Toil workflow from a different machine (#5544)
 * Toil history database now uses transactions properly for schema changes on Python <3.12. (#5579)
 * The Slurm batch system no longer crashes the leader when `scontrol show job` output contains a job with newlines in its fields (#5583). **Note that it is not possible to properly parse Slurm output on the oldest Slurm version we need to support.** Malicious users on the same cluster can construct jobs that mislead Toil about the state of its own jobs.
 * `--cleanWorkDir=always` now cleans more aggressively. (#5084)
 * Skip exporting some Makefile variables as it slows down Make (#5648)
 * Skip autoapi on most of the tests (#5648)
 * Handle new node descriptions and update EC2 instance types (#5651)






Thank you to our contributors: 
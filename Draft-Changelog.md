The following items should be added to the changelog for the next Toil release, at which point the list should be cleared. Add new items at the bottom:

# Version 5.6.0 Draft

## Changelog

### CWL

- CWL helper jobs: better disk & memory requirements #3834
- Upgrade to cwltool 3.1.20211004060744 #3833
  -   Fix erroneous URL encoding of final output filenames
  -    Remove temporary directories when cache dir is empty string.
        This also fixes https://github.com/common-workflow-language/cwltool/issues/1542
       (Intermediary outputs are not deleted after workflow completion)!
- Fix exception checking for `exit_code`; otherwise an `AttributeError` is raised instead of the correct exception (#3830)
- Bump cwltest from 2.1.20210626101542 to 2.2.20210901154959 and greater (#3848)
- Use latest cwltest 2.2.20211116163652 with @adamnovak 's changes

### Kubernetes
#3936:
- `--statusWait` option now exists to control frequency of the running/issued jobs message.
- Non-caching Kubernetes CWL conformance tests now place their JUnit test report file in the right place.
- Kubernetes batch system has additional debug logging
- Kubernetes `Job` objects created by Toil will now be automatically deleted by the cluster an hour after completion, instead of either never or whenever the Kubernetes cluster admins feel like it.

### Slurm
- The SlurmBatchSystem.Worker now knows how to coalesce status calls. This significantly reduces the load on the Slurm accounting and control system. (#3822)

### Misc

 * Fixed two typos found by Debian's lintian checks #3814
 * CI: Enable codeql-analysis for Python code #3825
 * Enabled Dependabot to check and test updates of our dependencies. (#3826)
 * Dependabot-suggested dependency updates and wider dependency version ranges #3851
 * Update docker module version (#3860)
 * Caching tests are less hard
 * Singularity wrapper will retry pulls
 * Service and function job names are now stored in the real name field
 * `ruamel.yaml` package constrained to a working, container-compatible version
 * CWL tests on Kubernetes now produce JUnit per-test logs
 * CWL tests on Kubernetes use a `cwltest` that can get logs from timed-out tests
 * CWL tests run fewer tests in parallel
 * Services that stop themselves successfully no longer return to the leader before jobs that officially depend on them
 * Deadlock detector is now mollified by job update activity
 * Random job graph tests can pack more jobs into smaller machines
 * Boto retry logic uses universal status-check function
 * `testServiceParallelRecursive` has a timeout

# Version 5.5.0 Draft 

# Version 5.4.0 Draft

Short description here if there are breaking changes or notable items.

## Changelog

### CWL
* Additional check for predecessors. (#3417)
* CWL 1.2 tests 35, 39, 42, and 56 now run (#3538, #3539, #3540, #3541)
* CWL tools which use input files where the paths are specified in the tool definition will now have their input files imported properly (#3538)
* `--bypass-file-store` lets `toil-cwl-runner` support `inplaceUpdateRequirement` (#3651)
* Warn users if a different cwltool version is installed from what Toil is meant to use (#3686)
* Add streaming feature for cwltoil when caching is disabled and the jobstore is not a local filesystem (#3694)

### WDL
* Internal update to the dictionary structures in AnalyzeWDL (#3416)

### Kubernetes
* Toil Kubernetes clusters can now use ephemeral instance SSDs on AWS (#3528)
* Kubernetes batch system no longer runs the root job an extra time on the cluster if it is a CWL local job (#3538)

### LSF
* LSF users don't get errors from lsadmin and bparams printed in their logs anymore. (#3751)

### Slurm
*  Don't set Config.statePollingWait to 1 by default. Fixing this allows the Slurm backend to query the SchedulerTimeSlice or AcctGatherNodeFreq for a sane default; the code to do so previously existed but was being bypassed. (#3774)

### Misc
* Allow setOptions to accept argparse groups. (#3426)
* Update dependencies (boto, boto3, futures) to be more recent and slightly more forgiving. (#3424)
* Update dev dependencies (pytest, pytest-cov, setuptools). (#3424)
* Better Google check when testing. (#3423)
* Retry on AWS throttling errors (#3483, #1837)
* Add an admin clean up script for simpledb domains and s3 buckets (#3373).
* AMI used to start AWS clusters is now reported
* Add make mypy back into cicd (#3530)
* Single machine batch system keeps better track of child processes so their children can be stopped (#3482)
* Provide additional info when "Permission denied" error is encountered when SSHing (#2006)
* Type hints added to:
    * `convert_units()` (#3589)
    * `printq()` (#3591)
    * `truncExpBackOff()` (#3591)
    * `__str__()` (#3591)
    * `call_command()` (#3591)
    * `encrypt()` (#3570)
    * `decrypt()` (#3570)
    * `main()` (#3598)
    * `loadModules()` (#3598)
    * `printHelp()` (#3598)
    * `printVersion()` (#3598)
    * toilStatus.py (#3623)
    * `src/toil/utils/toilDebugFile.py`(#3657)
    * src/toil/statsAndLogging.py (#3682)
    * src/toil/realtimeLogger.py (#3684)
    * src/toil/utils/toilStats.py (#3642)
* Allow users to change the local port where grafana is forwarded (#2131)
* Clean up docker containers by default.  Set `remove=False` in `apiDockerCall()` to leave the containers untouched and running. (#3505)
* Changes the encoding from binary to string in `tutorial_staging.py` and adds it under testing (#3668)
* Adjust leader.py expected file prefix for batch jobs stdout and stderr files. Fixes issue Batch systems stdout and stderr logs not reported back by leader (#3679)
* Job descriptions track the version number of the description, for debugging job description update logic (#3628)
* Debug logging for promise tracking has been expanded (#3628)
* Use streaming functions from the jobStore to unpickle jobs as opposed to downloading the whole file and reading it back (#3722)
* Add storage system to the AWS provisioner (##3714)
* Implement batched delete (the only batching possible) in the GoogleJobStore (#3301)
* Migrate cloud-config to ignition (#3487)
* AWS autoscaling groups for Toil Kubernetes clusters now balance across the zones in an AWS region (#3527)


_Bug Fixes_
* Ephemeral instance storage can again be mounted on AWS (#3500)
* `getNodeId()` now will always return something interpretable as a UUID (#3602)
* Torque jobs that'll take over 24 hours no longer produce an error (#3702)
* Add per-job environment variables to batch systems & set number of cores based on `job.cores` for OpenMP applications (#3573)
* Fixed chainedJobs AttributeError in leader.py (#3741)
* `readGlobalFile(symlink=False)` can no longer produce a hardlink to a symlink with FileJobStore and linked imports. (#3794)

Thank you to our contributors: !
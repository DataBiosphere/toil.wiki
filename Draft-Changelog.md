The following items should be added to the changelog for the next Toil release, at which point the list should be cleared. Add new items at the bottom:

# Version 6.0.0 Draft

## Changelog


### Highlighted Features Added
* Integrate ARM Docker builds to make multi-arch images. #3802
* WES support and server mode. #3779
* TES batch system prototype. #3821

### Breaking Changes
* Remove --disableCaching's true/false argument. #3869

### CWL
* CWL helper jobs: better disk & memory requirements. #3834
* CWL: safer test path generation for post-install testing. #3818
* More detailed names, which show up in job names sent to BatchSystem schedulers. #3941 (was #3893)

### Kubernetes
* Assign Kubernetes jobs an explicit TTL. #3936
* Wait for node creation. #3934

### Dependencies
* Enable Dependabot updates. #3827
* Multiple consolidated dependabot updates. #3851
* Update addict requirement from <2.3,>=2.2.1 to >=2.2.1,<2.5. #3861
* Bump cwltool to 3.1.20211107152837. (#3833 #3866 #3909)
* Bump cwltest from 2.1.20210626101542 to 2.2.20210901154959. #3848
* Bump flake8 from 3.8.4 to 4.0.1. #3847
* Allow more docker-py versions. #3860
* Remove pyyaml dependency. #3858

### Misc
* Update cleanup script. #3937
* Remove use of sys.maxsize. #3824
* Spelling fixes. #3814
* Add codeql-analysis for Python. #3825
* Update jobstore function names. #3809
* Move AMI functions to lib. #3810
* Add "make pyupgrade" (py36-plus). #3805
* Type hints.  #3930
* Coalesce status calls in slurm. #3822
* Python logging takes format values as *args. #3852
* Change quick test to a 10 minute timeout. #3843
* Add make uninstall to makefile. #3883
* Fix toil kill to find shared pid.log file (with unit test). #3941 (was #3932)

_Bug Fixes_
* Stop checkpoints from being reissued multiple times. #3931
* Don't consult LSF config when explicitly defining memory units. #3820
* Robustly remove state dirs. #3836
* Fix exception checking for exit_code. #3830
* Use exitStatus instead of exitReason for batch exit type comparison. #3839
* Update cwltest to improve K8 runs. #3935
* Consolidated CI Fixes. #3887
* Fix CWL conformance tests. #3891

Thank you to our contributors: @mr-c, @adamnovak, @w-gao, @jonathanxu18, @Hexotical, @tmooney, @nikhil, and @gmloose!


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
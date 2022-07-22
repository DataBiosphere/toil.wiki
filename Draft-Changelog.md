The following items should be added to the changelog for the next Toil release, at which point the list should be cleared. Add new items at the bottom:

# Version 6.0.0 Draft

## Changelog


### Highlighted Features Added

* Add launch cluster support for ARM (#3971)
* Add a new `aws_batch` batch system to run jobs on AWS Batch. (#3956)
* Toil is now usable as an AGC engine (#3904)


### Breaking Changes


### CWL

* Scatter job names: use period separator instead of square brackets. (#4008)
* Bump cwltool from 3.1.20220117131913 to 3.1.20220119140128 (#4018)
* Bump cwltool from 3.1.20220119140128 to 3.1.20220124184855 (#4020)
* Add the ability to stream logs to a directory on the host path rather than in the container. (#4005)
* CWL conformance tests are now under CI on ARM architecture (#3890)
* CWL `Directory` objects can now come from Amazon S3 (#4094)
* Fix wrong filename in output due to name conflict (#4139)
* Run CWL conformance tests via WES (#3876)
* the installed version of `cwltool` is now cached; lack of `cwltool` is now only sent to the `DEBUG` stream, not on `WARNING`(#4141)

### Kubernetes
* Toil Kubernetes jobs now understand `cloud.google.com/gke-preemptible=true` node labels and taints (#3946)
* Adds script to contrib folder for pod murder bot which runs on Sunday to cleanup hanging jobs over 2 days old in the Toil Kubernetes from CI runs. (#3749)
* Toil will no longer wait indefinitely on pods that are stuck in `ContainerCreating` (#4145)
* Toil will tell Kubernetes to create `TOIL_KUBERNETES_HOST_PATH` for its pods if it does not exist already (#4145) 


### Dependencies

* Toil server now requires Werkzeug 2. (#4011)
* Toil now accepts the newest 1.x `google-cloud-storage` module (#3889)


### Misc
* Enhanced Python type hints to verify fix in #3953 (#3975)
* Singularity is now installed from https://snapshot.debian.org/ so it can't change. (#4006)
* Toil server now typechecks when installed with Werkzeug 2. (#4011)
* Toil WES server now responds to `/engine/v1/status` to ease AGC integration (#3992)
* Use an `init` process that reaps zombies on toil clusters (#3965)
* Fixed many typos in comments (#4023)
* small type change as boto3-stubs fixed a bug; drop unneeded futures dependency (#4025)
* Update WES set up docs to include minimum viable Internet `docker-compose` config (#3875)
* Bring back kill loop in the single_machine batch system but with a timeout (#4070)
* WES server now keeps workflow state information separate from workflow scratch directory (#4048)
* WES server can keep workflow state information in S3 (#4048)
* Register pytest markers to suppress warnings (#4079)
* Cactus integration tests should work again (#4106)
* Added more tests for Toil's server mode and its integration with AGC components. (#4113)
* Reduced the time to time out CANCELING WES workflows to CANCELED. (#4113)
* Actually handle the case where the Toil workflow takes longer than our timeout to clean up after the Celery task is canceled. (#4111).
* Toil `JobStore` implementations now support listing files, and polling files to see if they are directories, for URLs they implement. (#4010)
* There are some potentially useful git hook scripts in contrib/hooks (#4105)
* Toil WES server now accepts requests that leave out workflow_params. (#4037)

_Bug Fixes_

* Toil now has a "coordination" directory, under /var/run if possible, for keeping lock files away from NFS. (#3880)
* Toil will no longer crash if the current user isn't in /etc/passwd. (#4056)
* Toil Docker images now use Ubuntu 20.04 and Mesos 1.11. (#4078)
* Change `toil kill` to use the job store shared file API to find `pid.log` (#3917)
* Toil no longer stores state in S3 at keys with an extra leading `/`. (#4109)
* S3 access can better work around not being allowed to `GetBucketLocation` (#4095)
* S3 file import works even if Toil is running in a Virtual Private Cloud with a special local-network S3 Endpoint set up, and the source bucket is in a different region from Toil and the job store bucket. (#4010)
* Toil now handles job deletes coming in late with FileJobStore, and warns instead of crashing (#4092).
* Toil's `qsub` commands will now pre-split the commands we want `qsub` to run (#4150)
* Grafana dashboard now works on ARM clusters (#3733).
* Make file job store only make case insensitive directories. (#2501)

Thank you to our contributors: @mr-c, @adamnovak, @w-gao, @jonathanxu18, @Hexotical, @tmooney, @nikhil, and @gmloose!


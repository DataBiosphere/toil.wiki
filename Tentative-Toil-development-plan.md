#December: 
* Release Toil 3.5 with tested autoscaling and polished documentation that includes notes on developing with Docker.  
* Start up regular release cycles after releasing Toil 3.5 so we can improve short term planning

#January:
* Finish testing framework to help with production pipeline release testing
* Improve logging, documentation, code examples
* Update CWL support to v1.0 
* Spark/service support and testing

#February:
* Main focus is polishing & stabilizing before starting to work on Azure next month. 
* Review the old batch system implementation & either bring them under CI or deprecate them. 
* Get Jenkins set up to analyze our unittest code coverage so we can catch more bugs up front. This also includes adding more test coverage & bug fixes, if needed. 
* Release Toil 3.7 emphasizing stability and user friendliness. This month is a little light on Toil goals so we will hopefully be able to get started on Azure support early. 

#March:
* Finish existing Azure job store 
* Write Azure provisioner
* Release Toil 3.8 with Azure support, tested via testing framework (dependent on multi-cloud support for test framework) 

#April:
* Start large Toil compute on Azure.
* Start working through ticket backlog to pay off technical debt on less-critical features. Namely, leader jobs would be a cool addition that would solidify the import/export functionality. Also natively support importing and export the redwood storage system
* Release Toil 3.9 with these enhancements.

#May:
* Possibly start work on improving Google job store and provisioner
* Evaluate demand for Toil web UI, possibly piggy-backing off of Mesos’ UI. 
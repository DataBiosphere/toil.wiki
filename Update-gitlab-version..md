Updating gitlab for ucsc-ci.com:

 - EC2 Instance is "allspark"

 - AWS account: platform-dev

 - Region: us-west-2

 - SSH Key is an AWS secret

To connect:

    ssh -i "allspark.pem" ubuntu@ec2-34-220-182-252.us-west-2.compute.amazonaws.com

Then run:

    sudo apt-get update

If the GPG Key is out of date, you may have to refresh it before running sudo apt-get update:

    curl -s https://packages.gitlab.com/gpg.key | sudo apt-key add -

Don't run sudo apt-get upgrade to update gitlab.

Gitlab may require multiple installs to upgrade.

Follow the upgrade paths here:

    https://docs.gitlab.com/ee/update/index.html#upgrade-paths

To see gitlab-ee versions:

    sudo apt-cache policy gitlab-ee

Install each version in the order described by the upgrade path and then update the server.  For example:

    sudo apt-get install gitlab-ee=13.0.14-ee.0
    sudo gitlab-ctl reconfigure && sudo gitlab-ctl restart
    sudo apt-get install gitlab-ee=13.1.11-ee.0
    sudo gitlab-ctl reconfigure && sudo gitlab-ctl restart
    sudo apt-get install gitlab-ee=13.8.4-ee.0
    sudo gitlab-ctl reconfigure && sudo gitlab-ctl restart

That's all folks.

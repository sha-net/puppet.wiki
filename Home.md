# Setting up Puppet

In this wiki we will install puppet as following:
* Puppet server on ubuntu 16.04 (master)
* Puppet agent on ubuntu 16.04
* Puppet agent on windows server
* Create Github repo (config, install) and branches (customer, version)

We will create a job to run as follow:
* Download configuration from git configuration (repo) with the requested customer config (branch)
* Download installation file from git version (repo) with the request version (branch)

![Diagram](https://github.com/sha-net/puppet/blob/master/Puppet.png)
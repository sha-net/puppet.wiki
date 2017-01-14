### Puppet agent installation...., what are the steps:

* Download and install the last and updated repo for our OS
* Update the system
* Install puppet agent
* Verify it is running every 30 minutes  
On your puppet agent (ubuntu 16.04) run the following:  

_cd ~_  
_wget https://apt.puppetlabs.com/puppetlabs-release-pc1-xenial.deb_  
_sudo dpkg -i puppetlabs-release-pc1-xenial.deb_  
_sudo apt-get update_  
_sudo apt-get install puppet-agent_    
edit the puppet.conf file and add the server under the [master]:
server = puppet.DOMAIN.COM (DOMAIN.COM is your master DNS)
Thats all, you now have puppet server installed... But, since the installation change the environment, you need to logout and login to the server or the user  

_sudo /opt/puppetlabs/bin/puppet resource service puppet ensure=running enable=true_  
This will verify that the agent start automatic and run every 30 minutes  

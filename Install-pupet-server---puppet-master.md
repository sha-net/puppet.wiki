### Puppet master installation...., what are the steps:
* Download and install the last and updated repo for our OS
* Update the system
* Install puppet master/server

### On your puppet master (ubuntu 16.04) run the following:
_cd ~_  
_wget https://apt.puppetlabs.com/puppetlabs-release-pc1-xenial.deb_  
_sudo dpkg -i puppetlabs-release-pc1-xenial.deb_  
_sudo apt-get update_
_sudo apt-get -y install puppetserver_  
replace the first line in the /etc/hosts file with the following: As "127.0.0.1 puppet.DOMAIN.COM localhost (DOMAIN.COM is your domain)   

Thats all. now you have puppet server installed...
But, since the installation change the environment, you need to **logout and login to the server or the user**

One last thing, if you would like to install on other OS/version, you will have to use the relevant repo  
So here is the link:  
* [https://apt.puppetlabs.com/](Puppet repo) 

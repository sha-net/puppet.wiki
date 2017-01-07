### Puppet master installation...., what are the steps:
* Download and install the last and updated repo for our OS
* Update the system
* Install puppet master/server

### On your puppet master (ubuntu 16.04) run the following:
cd ~  
wget https://apt.puppetlabs.com/puppetlabs-release-pc1-xenial.deb  
sudo dpkg -i puppetlabs-release-pc1-xenial.deb  
sudo apt-get update  
sudo apt-get -y install puppetserver  

Thats all, you now have puppet server installed...
But, since the installation change the environment, you need to **logout and login to the server or the user**

One last thing, if you would like to install on other OS/version, you will have to use the relevant repo  
So here is the link:  
* [https://apt.puppetlabs.com/](Puppet repo) 

### create the module
* mkdir -p /etc/puppetlabs/code/environments/production/modules/fileshare{manifests,templates}  
  
* vi /etc/puppetlabs/code/environments/production/modules/fileshare/manifests/init.pp  
class fileshare {  
 file { '/etc/puppetlabs/puppet/fileserver.conf':  
  ensure  => file,  
  content => template('fileshare/fileshare.conf.erb'),  
  \# Loads /etc/puppetlabs/code/environments/production/modules/fileshare/templates/fileshare.conf.erb  
 }  
}  

* vi /etc/puppetlabs/code/environments/production/modules/fileshare/templates/fileshare.conf.erb  
[files]  
  path /etc/puppetlabs/code/environments/production/manifests/files  
  allow *
  
### create the profile and role  
* mkdir /etc/puppetlabs/code/environments/production/manifests/modules/profile/manifest  
* mkdir /etc/puppetlabs/code/environments/production/manifests/modules/role/manifest  
* vi /etc/puppetlabs/code/environments/production/manifests/site.pp  
node 'puppet.aws-prod.perfectomobile.com' {  
  include role::puppetmaster  
}  
* vi /etc/puppetlabs/code/environments/production/manifests/modules/role/manifest/puppetmaster.pp  
class role::puppetmaster {  
  include profile::base  
  include profile::fileshare  
}  
* vi /etc/puppetlabs/code/environments/production/manifests/modules/profile/manifest/fileshare.pp  
class profile::fileshare {  
 class {'fileshare':}  
}    
* vi /etc/puppetlabs/code/environments/production/manifests/modules/profile/manifest/base.pp  
class profile::base{  
  notify {"shavit test": }  
}  
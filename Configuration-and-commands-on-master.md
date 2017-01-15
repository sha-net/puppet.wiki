### Now that all installation done, we need to change some small things and understand  

Puppet agent use certificate to connect to the master  
The master need to know and approve the agent (once)  
* Lets approve the agent (on the master server):  
_puppet cert list_  
This command will print the requested host, that still not approved.  
* Lets approve it(on the master):  
_puppet cert sign --all_  
Or you can just approve the specific host by:  
_puppet cert sign <hostname copy from the list>_  

### Now that we have the connection between the muster and the agent we need to write some job (puppet call it manifest):  
* We will write a job to run on windows and linux  
* The job will copy the git.exe installation to the windows machine and will install the package on linux  
* We will download the relevant branch from git (and we will create a repo with branch on github)  

### puppet share files  
* vi /etc/puppetlabs/puppet/fileserver.conf  
[files]  
  path /etc/puppetlabs/code/environments/production/manifests/files  
  allow *    
  
### puppet share file - copy_files_from_server_to_clinet.pp  
class copyfiles {  
  file { 'copy git-install.exe':  
    path => "c:\\git-install.exe",  
    source => 'puppet:///files/git/git-install.exe',  
  }  
}  

### puppet git clone
sudo puppet module install puppetlabs/vcsrepo  
* create file - gitclone.pp  
class git::gitclone {  
  file { 'copy git-install.exe':  
    path => "c:\\git-install.exe",  
    source => 'puppet:///files/git/git-install.exe',  
  }  

  package { "Git version installation":  
    ensure          => installed,  
    source          => 'c:\\git-install.exe',  
    install_options => ['/VERYSILENT']  
  }  

  vcsrepo { "c:\\baseconfig":  
    ensure   => present,  
    provider => git,  
    source   => "https://github.com/sha-net/baseconfig.git",  
    revision => 'master',  
  }  
}  




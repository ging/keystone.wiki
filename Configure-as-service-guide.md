If you want to add the keystone to init.d to run it as a service there are several possibilities. You can try to reuse the scripts provided with keystone or you can add the following file to etc/init:

**etc/init/keystoneoauth2.conf**
`# keystoneoauth2 - keystoneoauth2 job file`  

`description "Keystone server extended to use OAuth2.0"`  
`author "Enrique G. Navalon <garcianavalon@gmail.com>"`  

`start on (local-filesystems and net-device-up IFACE!=lo)`  
`stop on runlevel [016]`  

`# Automatically restart process if crashed`  
`respawn`  

`setuid root`  

`script`  
    `cd /home/isabel/keystone-idm-with-oauth2/`  
    `#activate the venv`  
    `. .venv/bin/activate`  
    `#run keystone`  
    `bin/keystone-all`  
`end script`  
Run it with `sudo service keystoneoauth2 start`
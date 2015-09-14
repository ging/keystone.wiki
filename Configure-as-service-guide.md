### DEPRECATED - Important: This wiki documentation is deprecated. Please use the documentation included in the [main README of this project](https://github.com/ging/fiware-idm/blob/master/README.md)

If you want to add the keystone to init.d to run it as a service there are several possibilities. You can try to reuse the scripts provided with keystone or you can add a .conf file to etc/init. Here is a basic template.

Run it with `$ sudo service keystone_idm start`

**etc/init/keystone_idm.conf**  
`# keystone_idm - keystone_idm job file`  
`description "Service conf file for the IdM backend based in Keystone"`  
`author "Enrique Garcia Navalon <garcianavalon@gmail.com>"`  
`start on (local-filesystems and net-device-up IFACE!=lo)`  
`stop on runlevel [016]`  
`# Automatically restart process if crashed`  
`respawn`  
`setuid root`  
`script`  
    `cd $absolute_keystone_path`  
    `#activate the venv`  
    `. .venv/bin/activate`  
    `#run keystone`  
    `bin/keystone-all`  
`end script`  

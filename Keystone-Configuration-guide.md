Quick notes on how to configure a development Keystone server. For a more up-to-date and in-depth documentation please head to the official Keystone Documentation: http://docs.openstack.org/developer/keystone/developing.html  

## Configuration
* Create a basic configuration file  
`$ cp etc/keystone.conf.sample etc/keystone.conf`  
* Create the database  
`$ bin/keystone-manage db_sync`  
* Create tables for the OAuth2.0 extension  
`$ bin/keystone-manage db_sync --extension=oauth2`  
* Run the server  
`$ tools/with_venv.sh bin/keystone-all`  

## Initial sample data
With the server open, on a different terminal run:  
`$ OS_SERVICE_TOKEN=ADMIN tools/with_venv.sh tools/sample_data.sh`
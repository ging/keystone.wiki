### DEPRECATED - Important: This wiki documentation is deprecated. Please use the documentation included in the [main README of this project](https://github.com/ging/fiware-idm/blob/master/README.md)

### NOTE:  
If you are planning to use this Keystone as the back-end for FIWARE [Identity Manager](https://github.com/ging/horizon/wiki) take a look at this other project for automatic installation, configuration and sample data utilities https://github.com/ging/idm_deployment
***

Quick notes on how to configure a development Keystone server. For a more up-to-date and in-depth documentation please head to the official Keystone Documentation: http://docs.openstack.org/developer/keystone/developing.html  

## Configuration
* Create a basic configuration file  
`$ cp etc/keystone.conf.sample etc/keystone.conf`  

_Run the following commands with the .venv activated or with `tools/with_venv.sh`_  
* Create the database  
`$ tools/with_venv.sh bin/keystone-manage db_sync`  
* Create tables for the OAuth2.0 extension  
`$ tools/with_venv.sh bin/keystone-manage db_sync --extension=oauth2`  
* Create tables for the Fiware Roles extension  
`$ tools/with_venv.sh bin/keystone-manage db_sync --extension=roles`  
* Run the server  
`$ tools/with_venv.sh bin/keystone-all`  

## Initial sample data
Keystone comes with a script to initialize the database with some projects and users and the basic openstack services and endpoints. This is enough to start using Keystone in a testing envinronment but if you intend to use it as the back-end for FIWARE [Identity Manager](https://github.com/ging/horizon/wiki) take a look at this other project for automatic installation, configuration and sample data utilities https://github.com/ging/idm_deployment  

With the server open, on a different terminal run:  
`$ OS_SERVICE_TOKEN=ADMIN tools/with_venv.sh tools/sample_data.sh`  
**IMPORTANT NOTE**  
Running the script like that will create you a serivce catalog with all IP addresses set to _localhost_. If we are not setting up a development Keystone server we have to run the script with the following variables set to IPs of the machines where those services are running (typically all the address where keystone is installed):  
`$ OS_SERVICE_TOKEN=ADMIN CONTROLLER_PUBLIC_ADDRESS=IP  CONTROLLER_ADMIN_ADDRESS=IP  CONTROLLER_INTERNAL_ADDRESS=IP  tools/with_venv.sh tools/sample_data.sh`
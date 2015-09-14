### DEPRECATED - Important: This wiki documentation is deprecated. Please use the documentation included in the [main README of this project](https://github.com/ging/fiware-idm/blob/master/README.md)

### NOTE:  
If you are planning to use this Keystone as the back-end for FIWARE [Identity Manager](https://github.com/ging/horizon/wiki) take a look at this other project for automatic installation, configuration and sample data utilities https://github.com/ging/idm_deployment

***

Quick notes on how to install a keystone server on Ubuntu. For more up-to-date and in-depth documentation please take a look at the official Keystone documentation: http://docs.openstack.org/developer/keystone/index.html  
## Setting up the environment
* Get the code:  
`$ git clone https://github.com/ging/keystone.git`  
`$ cd keystone`  
* System dependencies:  
`$ sudo apt-get install python-dev libxml2-dev libxslt1-dev libsasl2-dev libsqlite3-dev libssl-dev libldap2-dev libffi-dev`  
* Python dependencies:  
`$ python tools/install_venv.py`  
* Verify  
`$ source .venv/bin/activate`  
`$ python`  
`>>> import keystone`  
`>>>`  
* Create default configuration file  
`$ cp etc/keystone.conf.sample etc/keystone.conf`  
* Head to [[Keystone Configuration guide]] to setup your server  

### Important Note  
If you want to use a mysql database you need to run the following command, as python mysql library is not included by default in keystone:  
`$ tools/with_venv.sh pip install mysql-python`

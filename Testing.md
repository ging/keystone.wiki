### DEPRECATED - Important: This wiki documentation is deprecated. Please use the documentation included in the [main README of this project](https://github.com/ging/fiware-idm/blob/master/README.md)

To test we use the keystone built in system for testing using **tox** and **testr**
Execute all tests: `$ sudo tox`  
Execute the extension tests: `sudo tox -e py27 --  keystone.tests.test_v3_oauth2`  
Podemos usar `-e debug` si queremos usar pdb en los tests. Debuguear el código de la extension no se puede, para eso hay que testear a mano arrancandolo con **keystone-all** y haciendo las llamadas desde otra consola.  
References:  
http://docs.openstack.org/developer/keystone/developing.html#testing  
https://wiki.openstack.org/wiki/Testing#Unit_Tests  
https://wiki.openstack.org/wiki/Testr   

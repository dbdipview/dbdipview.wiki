### Installation
Prerequisites: a dedicated server with (e. g. Ubuntu 24.04 or 22.04 LTS), Apache2, PHP, PostgreSQL, Java JRE. Set up ```pg_hba.conf```, ```apache2.conf``` and ```postgresql.conf```. Create two database accounts: administrator (e.g. ddvadmin) or simply use postgres, and read-only user (e.g. ddvreader). Download the ZIP file from the master branch in GitHub and extract it in your $HOME, or use git:

```
$ cd ~ ; git clone https://github.com/dbdipview/dbdipview.git
```

and we can already set Apache DocumentRoot on our test server:
```
$ sudo chmod o+x ~ ; cd /var/www/html
$ sudo ln -s ~/dbdipview/www dbdipview
```
Now open the configuration file for the administration module ```configa.php``` and set the database administration user name and password. Also, check the folder names and the path for the SIARD installer tool:
```
$ cd ~/dbdipview/admin
$ cp configa.php.template configa.php
$ editor configa.php
```
To enable access, edit ```config.php``` and set the database end-user with read-only rights. Then, change the title text in the ```confighdr.php``` file. 
```
$ cd ~/dbdipview/www/config
$ cp config.php.template config.php
$ editor config.php
$ cp confighdr.php.template confighdr.php
$ editor confighdr.php
```

Start the administrator menu for the first time and let it complete the setup. For example:
```
$ cd ~/dbdipview
$ php admin/menu.php
Initialization. Creating: /home/ddv/dbdipview/www/data/
Initialization. Creating: /home/ddv/dbdipview/admin/siard/
Initialization. Creating: /home/ddv/dbdipview/www/data/config.json
Initialization. Creating: /home/ddv/dbdipview/records/DIP0/
Initialization. Creating: /home/ddv/dbdipview/records/DIP0unpacked/
```
Now you are ready to use dbDIPview. Let's continue with test and demo cases.

### Automated deployment of all test and demo cases
For the TestAndDemo databases, the creation of the packages and their deployment are done with a single command. First, the old databases will be deactivated and removed, then the packages will be rebuilt. The packages will then be copied into the target folder, and finally, the databases will be deployed:
```
$ chmod +x ./testing/run/run_all.sh
$ ./testing/run/run_all.sh
```
Now you can open http://yourHostName/dbdipview in the browser and check the viewer with any of the TestAndDemo databases. You can familiarize yourself with the various options offered by the application, or even modify the test cases and deploy them again with ```run_all.sh```. This time you can use verbose option ```-v``` to get a better overview. 

To get more familiar with the package combinations and deployment details, check the Quick Start Details page. But first, deactivate the databases as if you wanted to remove the DIP when its dissemination request is not valid anymore:
```
$ ./testing/run/run_all.sh -r
```

### User Access
The entry point is the address http://yourHostName/dbdipview where the user uses a drop-down menu to select the desired access to one of the databases that were installed with the public access.

Alternatively, the user's redirection to the dbDIPview server (from a web page, the archive finding aid, or the ordering system) can be implemented with an access token. In this case, the address of a specific deployed database is http://yourHostName/dbdipview/login.htm?c=token.

The third possibility is to use database and viewer names: http://yourHostName/dbdipview/login.htm?d=db&v=viewer. 

The entry point mode can be configured in the ```confighdr.php``` based on security requirements. For example, set loginMenuLevel to 2 to force access with the token.

For some scenarios, it may be beneficial that a database can be installed in more than one instance (e.g. redacted and complete), or different viewers need to be used for the same database.

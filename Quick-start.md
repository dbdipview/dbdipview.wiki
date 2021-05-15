### First Installation
Prerequisites: a dedicated server with Ubuntu (e.g. 20.04 or 18.04 LTS), Apache2, PHP, PostgreSQL, OpenJDK-8-JRE. Set up ```pg_hba.conf```, ```apache2.conf``` and ```postgresql.conf```. Create two database accounts: administrator (or use postgres) and end-user (e.g. ddvreader). Download the ZIP file from the master branch in GitHub and extract it in your $HOME, or simply use git:

```
$ cd ~ ; git clone https://github.com/dbdipview/dbdipview.git
```

and we can already set Apache DocumentRoot:
```
$ cd /var/www/html
$ sudo ln -s ~/dbdipview/www dbdipview
```
Now open the configuration file for the administration module ```configa.txt``` and set the admin user name and password. Also, check the folder names and the path for the SIARD installer tool:
```
$ cd ~/dbdipview/admin
$ cp configa.txt.template configa.txt
$ editor configa.txt
```
To enable access, edit ```config.txt``` and set the end-user with read-only rights. Then, change the title text in the ```confighdr.txt``` file. 
```
$ cd ~/dbdipview/www
$ cp config.txt.template config.txt
$ editor config.txt
$ cp confighdr.txt.template confighdr.txt
$ editor confighdr.txt
```

Start the administrator menu for the first time and let it complete the setup. For example:
```
$ cd ~
$ php ~/dbdipview/admin/menu.php
Initialization. Creating: /home/ddv/dbdipview/www/data/
Initialization. Creating: /home/ddv/dbdipview/admin/siard/
Initialization. Creating: /home/ddv/dbdipview/www/data/config.json
Initialization. Creating: /home/ddv/dbdipview/records/DIP0/
Initialization. Creating: /home/ddv/dbdipview/records/DIP0unpacked/
```
Now you are ready to use dbDIPview. To start, you can install the test and demo cases using the administration module and access the databases with the access module.

### Automated installation of all test and demo cases
For the TestAndDemo databases, you can create the packages and install them with a single command. First, the old databases will be deactivated and removed, then the packages will be rebuilt (i.e. "creation of AIP"). The packages will be copied into the target folder, and finally, the databases will be deployed (i.e. "DIP available):
```
$ ~/dbdipview/testing/run/run_all.sh
```
Now you can open http://yourHostName/dbdipview/login.htm in the browser and check the viewer with any of the Test And Demo databases. You can review and modify the test cases and deploy them again with ```run_all.sh```. This time you can use option -v to get a better overview. 

To get more familiar with the deployment details, follow the step-by-step instructions below on how to work with ```menu.php```. But first, deactivate the databases as if you wanted to remove the DIP when its dissemination request is not valid anymore:
```
$ ~/dbdipview/testing/run/run_all.sh -r
```

### Creation of a dbDIPview package
More package combinations are possible for single access, but this is a typical and most simple scenario:

* One viewer configuration package is created for one database. Nevertheless, we can use it with other databases with the same structure.
* To prepare a viewer, we have to create ```queries.xml``` based on the template in the folder ```dbdipview/packager```, and a configuration file ```list.txt```. Both files are stored in a dbDIPview viewer package (aka DDV).

### Deployment of a single database
The administration menu allows us to do step by step operations like:
* Define the target database.
* Select the desired package to be deployed.
* Restore the database content (using the SIARD package or CSV, or dedicated external tool). 
* Unpack and activate the corresponding dbDIPview viewer package. 

All available options are available with option -a, even though there is no need to use them in such a way:
```
$ php ~/dbdipview/admin/menu.php -a
```
We execute the menu options following the desired workflow. Different package types and workflows are possible. Therefore we choose the right workflow with a command option. Available workflows:
```
$ php ~/dbdipview/admin/menu.php -h
Usage: php menu.php [OPTIONS]
   -o         order workflow
   -e         extended DDV package workflow
   -s         SIARD workflow
   -p <file>  deploy an order
   -r <file>  remove an an order
   -d         debug mode
   ...
```
After setting up the database and the related viewer, users can access the data via the browser. In the end, the administration module allows us to deactivate the viewer and delete the restored copy of the database.

### Description of examples 
We use the regression test cases with prepared folder structure and viewer information. They are intended to test various package combinations and various features of the tool, including search functionality. Together with building and installing the packages, each test case tests and demonstrates some functionality of the database access. The databases can all be activated with a single command. In order to get familiar with all options, please follow the steps described below. To configure your own database viewer, check these examples to find the pieces you will need as examples.

The examples are available in folder ```~/dbdipview/testing```. For real database content ingest projects, you will use other folders (e.g. ```~/dbdipview/records/SIP/```).

#### Test case 2
Scenario: Creation of an extended viewer package (DDV EXT) with database data and viewer information. There is no SIARD package involved.

Areas: Queries, report title/subtitle, save the output as a CSV file, external files as LOBs in the file system are displayed as thumbnails or links, a test of various CSV input files, subselect with parameters, use of a VIEW, database column descriptions are shown as infotip. 

After examining the contents of the ```TestAndDemo2``` folder, you could try to modify the ```queries.xml```. In this case, validate the content:
```
$ php ~/dbdipview/packager/createPackage.php -s ~/dbdipview/testing/TestAndDemo2
```
Now we will build an extended viewer package (DDV EXT). It contains the data from the ```data``` folder and configuration information from the ```metadata``` folder. As a target folder, we use ```records/DIP0``` where the DDV EXT package is immediately available for testing the server module:

```
$ php ~/dbdipview/packager/createPackage.php -s ~/dbdipview/testing/TestAndDemo2 -t ~/dbdipview/records/DIP0 -n TestAndDemo2
```
The optional order file for this example is already prepared and we copy it into the DIP0 folder:

```
$ cp ~/dbdipview/testing/TestAndDemo2/package/order* ~/dbdipview/records/DIP0/
```
Now we are ready to deploy the DDV EXT package with the administrator menu.

##### Method 1:
In case we have automated order processing in place, at a certain stage, the content of the AIP is made available for deployment as a database DIP. An additional file should be created at this stage to enable quick installation with a single command, like in this example:

```
$ php ~/dbdipview/admin/menu.php -p order_TestAndDemo2.xml
```
You may also choose to process the order via the menu:
```
$ php ~/dbdipview/admin/menu.php -o
 dbDIPview administration tool
 c  Show current configuration
 os (Order) select
 oi (Order) deploy
 od (Order) remove
 ...
```
##### Method 2: 
We mainly use the manual installation for testing the new packages step by step. In the stage of preparing a new package, it is convenient to have some control and feedback for each step. If redaction is enabled (as is the case in this example), we can trigger it before activating access.
```
$ php ~/dbdipview/admin/menu.php -e
 dbDIPview administration tool 
 c  Show current configuration
 d  Enter database container name
 0  Create a database container
 V1 (EXT) Select a package
 1  (DDV) Select a package
 5  Redact tables
 6  Activate access
 ...
```
#### Test case 3
Scenario: We have two SIARD packages that are both deployed to a single database. Also, we create a viewer package (DDV) with viewer information to be used with this database content.

Areas: Queries, use of search, dropdown search parameters, examples of SQL code, use of mandatory search parameters, use of BLOBs with RTF, pdf, and tiff, installation of more than one SIARD packages, selection of SIARD installer (DBPTK or SDIARD Suite).

Examine the contents of the ```TestAndDemo3``` folder and then build the DDV package with representation information:

```
$ php ~/dbdipview/packager/createPackage.php -s ~/dbdipview/testing/TestAndDemo3 -t ~/dbdipview/records/DIP0 -n TestAndDemo3
```
Copy the packages into the DIP0 folder. Also, the SIARD packages are copied there.
```
$ cp ~/dbdipview/testing/TestAndDemo3/package/TestAndDemo3* ~/dbdipview/records/DIP0/
$ cp ~/dbdipview/testing/TestAndDemo3/package/order* ~/dbdipview/records/DIP0/
```
Now we start deployment with the administrator menu.

##### Method 1:
Quick installation (as described in the previous test case):
```
$ php ~/dbdipview/admin/menu.php -p order_TestAndDemo3.xml
```
##### Method 2: 
Manual installation. Here we have two SIARD files and a related DDV package. We execute all these steps in a sequence. Note that we need to select and install each SIARD package. We have to choose to select the SIARD installer, however, the test cases are tested with DBPTK. But first, a dbDIPview package has to be selected as it keeps the information about which schemas need to be granted the access rights. And the same package is also used for access activation.
```
$ php ~/dbdipview/admin/menu.php -s
 dbDIPview administration tool 
 c  Show current configuration
 d  Enter database container name
 0  Create a database container
 1  (DDV) Select a package
 p  (SIARD) Select a package
 5  Redact tables
 6  Activate access
 ...
```
#### Test case 4
Scenario: The SIARD package contains only the structure of the database. The table content is in the EXT DDV package. A table is populated with the content of two CSV files.

Areas: Combinations of packages, empty SIARD file, and tables stored as CSV files in an EXT DDV package.

Examine the contents of the ```TestAndDemo4``` folder and then build the EXT DDV package with table content and representation information. Follow the same steps as in the previous test case. Use arrows for navigation between commands. With an order file, the deployment and activation are simple. When we use the administrator menu, we must select and unpack the EXT DDV package, then select and deploy a SIARD package, and then upload the table content from EXT DDV. Before the activation, we can choose the redaction.

#### Test case 5
Scenario: Similar to the previous test case 4. Let's assume the AIP as our source of the packages is stored on the WORM device. Later we decide to update the viewer information. We do not change the original AIP, and we create a DDV package with updated queries. We also decide to add a VIEW now to be used with our new queries.

Areas: Combinations of packages, empty SIARD file and tables stored as CSV files in an EXT DDV package, and additional DDV package with updated viewer configuration.

Examine the contents of the ```TestAndDemo5``` folder and then build the DDV package with representation information. Follow the same steps as in previous test cases.

#### Test case 6
Scenario: A database is already up and running as a result of separate installation ( e.g. other TestAndDemo). We just want to use a separate access package (DDV) with a different set of queries.

Areas: Combinations of packages.

Examine the contents of the ```TestAndDemo6``` folder and then build the DDV package with representation information. Follow the same steps as in previous test cases.

### User Access
The entry point is the address http://yourHostName/dbdipview/login.htm where the user uses a drop-down menu to select the desired access to one of the databases that were installed with the public access.

Alternatively, the user's redirection to the dbDIPview server (from a web page, the archive finding aid, or ordering system) can be implemented with a target database id. In this case, the address is like http://yourHostName/dbdipview/login.htm?c=databaseid.

The third possibility is to use database and viewer names: http://yourHostName/dbdipview/login.htm?d=db&v=viewer. For some scenarios, it may be beneficial that a database can be installed in more than one instance (e.g. redacted and complete), and different viewers can be used for the same database (e.g. simple and advanced).

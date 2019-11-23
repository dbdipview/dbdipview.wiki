### First Installation
Condensed description of preparing the dedicated server: install linux (Ubuntu 18.04 LTS), Apache2, php, postgreSQL, openjdk-8-jre; set up: pg_hba.conf, apache2.conf, postgresql.conf; create two database accounts: administrator (e.g. postgres) and end-user (e.g. ddvreader); download dbDIPview ZIP from github and extract it on the target server; set Apache DocumentRoot (dbdipview/www).

Now open ```configa.txt``` and set the database administrator and DBPTK version for the administration module:
```
$ cd ~/dbdipview/admin
$ cp configa.txt.template configa.txt
```
Edit ```config.txt``` and ```confighdr.txt``` and set the read-only end-user for the access module:
```
$ cd ~/dbdipview/www
$ cp config.txt.template    config.txt
$ cp confighdr.txt.template confighdr.txt
```

Start the administrator menu for the first time and let it complete the set up. For example:
```
$ cd ~/dbdipview
$ php admin/menu.php
Initialization. Creating: /home/ddv/dbdipview/www/data/
Initialization. Creating: /home/ddv/dbdipview/admin/siard/
Initialization. Creating: /home/ddv/dbdipview/www/data/config.json
Initialization. Creating: /home/ddv/dbdipview/records/DIP0/
Initialization. Creating: /home/ddv/dbdipview/records/DIP0unpacked/
```

### Creation of a dbDIPview package
More package combinations are possible for a single access but this is a typical scenario:

* One viewer configuration package is created for one database. Nevertheless, we can use it with other databases with the same structure.
* To prepare a viewer we configure queries in an XML file based on the template in the folder ```dbdipview/doc```, and a configuration file ```list.txt```. Both files are built into a dbDIPview viewer package (aka DDV).

Before the first use please change the permission for the package creator:

```
$ cd ~/dbdipview/packager
$ chmod +x createPackage.sh
```

### Deployment of a single database
The administration menu allows us to do step by step operations like:
* Define the target database.
* Select the desired package.
* Restore the database content (using the SIARD package or CSV, or dedicated external tool). 
* Unpack and activate the corresponding dbDIPview viewer package. 

The available options are available with option -a, even though there is no need to use them in such a way:
```
$ php ~/dbdipview/admin/menu.php -a
```
We execute the menu options following the typical order for the chosen workflow. But different workflows are possible therefore we choose the right one with a command option. Available workflows:
```
$ php ~/dbdipview/admin/menu.php -h
Usage: php menu.php [OPTIONS]
   -o         show order related options
   -e         show options for extended DDV package
   -s         show SIARD related options
   -p <file>  deploy an order XML file
   ...
```
After setting up the database and the related viewer the user can access the data via the browser. In the end, the administration allows us to deactivate the viewer and delete the restored copy of the database.

### Two examples 
We will use the test cases with prepared folder structure and viewer information. They are rather complex because they are meant for regression testing. 
#### Test case 1
This one is reserved for you.
#### Test case 2
Scenario: Creation of an extended viewer package (DDV EXT) with database data and viewer information. There is no need for a SIARD package.

Areas: Queries, external files as LOBs, displayed as thumbnails or links, test of various CSV input files, automated run with XML, etc. 

After examining the contents of the ```TestAndDemo2``` folder we will first create an extended viewer package (DDV EXT). It will contain the data from the ```data``` folder and configuration information from the ```metadata``` folder. The DDV EXT package will be created in the ```records/DIP0``` where it is immediately available for the server module:

```
$ cd ~/dbdipview/packager
$ ./createPackage.sh ~/dbdipview/testing/TestAndDemo2 \
                     ~/dbdipview/records/DIP0/ TestAndDemo2
```
The optional order file for this example is already prepared and we will copy it into the DIP0 folder:

```
$ cp ~/dbdipview/testing/TestAndDemo2/package/order* \
     ~/dbdipview/records/DIP0/
```
Now we are ready to deploy the DDV EXT package with the administrator menu.
##### Method 1:
In case we have automated order processing in place, at a certain stage, the content of the AIP will be prepared for deployment as a database DIP. An additional file should be created at this stage in order to enable the next one - quick installation with a single command, like in this example:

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
```
##### Method 2: 
Manual installation is mainly used for testing the new packages step by step. In the stage of preparing a new package, it is convenient to have some control and feedback for each step. If redaction is enabled (as is the case in this example) we can trigger it before activating access.
```
$ php ~/dbdipview/admin/menu.php -e
 dbDIPview administration tool 
 c  Show current configuration
 d  Enter database container name
 0  Create a database container
 V1 (EXT) Select a package
 V2 (EXT) Unpack selected package
 V3 (EXT) Create empty schema
 V4 (EXT) Populate the schema tables with the data
 5  Redact tables
 6  Activate access
```
#### Test case 3
Scenario: Creation of a viewer package (DDV) with viewer information for the tables in two SIARD packages that are both deployed to a single database. The viewer package will be stored to be used with its corresponding AIP packages with database contents.

Areas: Queries, use of BLOBs, a test of automated run with an order XML file.

Examine the contents of ```TestAndDemo3``` folder and then create the DDV package with representation information:

```
$ ./createPackage.sh ~/dbdipview/testing/TestAndDemo3 \
                     ~/dbdipview/records/DIP0/ TestAndDemo3
```
Copy the packages into the DIP0 folder. Also the SIARD packages are copied there.
```
$ cp ~/dbdipview/testing/TestAndDemo3/package/TestAndDemo3* \
     ~/dbdipview/records/DIP0/
$ cp ~/dbdipview/testing/TestAndDemo3/package/order* \
     ~/dbdipview/records/DIP0/
```
Now we start deployment with the administrator menu.

##### Method 1:
Quick installation (as described in the previous test case):
```
$ php ~/dbdipview/admin/menu.php -p order_TestAndDemo3.xml
```
##### Method 2: 
Manual installation. Here we have two SIARD files and a related DDV package therefore we will execute all these steps in a sequence, but commands p and s will be executed for each SIARD package. But first a dbDIPview package has to be selected as it keeps the information about which schemas need to be given the access rights. And the same package is also used for access activation.
```
$php ~/dbdipview/admin/menu.php -s
 dbDIPview administration tool 
 c  Show current configuration
 d  Enter database container name
 0  Create a database container
 1  (dbDIPview) Select a package
 p  (SIARD) Select a package
 s  (SIARD) Deploy selected package
 5  Redact tables
 6  Activate access
```
### User Access
The entry point is the address http://yourHostName/dbdipview/login.htm where the user selects the desired access for one of the databases that we have just installed.

User's redirection from the archive finding aid or ordering system to the dbDIPview server can be implemented in two ways:
* the URL parameter is a unique target database id,
* URL redirects to the selection menu where all "public" databases are available through a drop-down menu.
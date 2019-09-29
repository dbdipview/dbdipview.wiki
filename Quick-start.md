### First Installation
Condensed description of preparing the dedicated server: install linux (Ubuntu 18.04 LTS), Apache2, php, postgreSQL, openjdk-8-jre; set up: pg_hba.conf, apache2.conf, postgresql.conf; prepare two postgres accounts: admin user and a read-only user (ddvreader); downloaded dbDIPview ZIP from github and extract it on the target server; take care about apache DocumentRoot (dbdipview/www).
```
$ cd ~/dbdipview/admin/
$ cp configa.txt.template configa.txt
```
Now edit ```configa.txt``` and set values for: DBADMINUSER, PGPASSWORD, JAR.
```
$ cd ~/dbdipview/www
$ cp config.txt.template    config.txt
$ cp confighdr.txt.template confighdr.txt
```
Edit ```config.txt``` and ```confighdr.txt``` and set values for userName and password.

Start the adminstrator menu for the first time to complete the set up:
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
* One viewer configuration package will be created for one database. Nevertheless, we can use it with all databases with the same structure.
* Create an XML file with your first query. The XML template is in the folder ```dbdipview/doc```.
* Build the dbDIPview package. Note that the package can optionally include the complete database content (CSV). First, change the permission for the package creator:

```
$ cd dbdipview/packager
$ chmod +x createPackage.sh
```

### Deployment of a single database
The administration menu allows us to do step by step operations like:
* Define the target database.
* Select the desired package.
* Restore the database content (using the SIARD package or CSV, or dedicated external tool). 
* Unpack and activate the corresponding dbDIPview viewer package for this schema. 

We can check all available options:
```
$ cd ~/dbdipview
$ php admin/menu.php -a
```
We execute the menu options following their typical order. But different threads are possible therefore we always choose the right on with a command option. Available threads:
```
$ cd ~/dbdipview
$ php admin/menu.php -h
Usage: php menu.php OPTIONS
   -h         this help
   -o         show order related options
   -e         show options for extended DDV package
   -s         show SIARD related options
   -p <file>  immediately process order xml file
   -d         debug mode
   -a         show all options
```
The user can now use the browser to access the information in the database. Similarly, the access can be deactivated and the restored copy of the database deleted.

### Quick start 
For the demonstration, we will use the test cases with prepared folder structure and viewer information. Unfortunately, they are rather complex because they are meant for regression testing. 

#### Test case 2
Scenario: Creation of an extended viewer package (DDV EXT) with database data and viewer information. Because the database data will be stored in this package, no corresponding SIARD package will exist in the long-term storage.

Areas: Queries, Use of external files as LOBs, Test of automated run with xml.

First create an extended viewer package (DDV EXT). It will contain the data from the ```data``` folder.
```
$ cd dbdipview/packager
$ ./createPackage.sh ~/dbdipview/testing/TestAndDemo2 \
                     ~/dbdipview/records/DIP0/ TestAndDemo2
```
We need to copy the optional order file into the DIP0 folder - usually contents of the AIP would be copied there.
```
$ cp ~/dbdipview/testing/TestAndDemo2/package/order* \
     ~/dbdipview/records/DIP0/
```
Now we start deployment with the administrator menu.

Method 1:
quick installation
```
$ php ~/dbdipview/admin/menu.php -p order_TestAndDemo2.xml
```
Method 2: 
manual installation, mainly used for testing the packages step by step:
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
 6  Activate access
```
This can be done automatically. However, in the stage of preparing a new package, it is convenient to have some control and feedback.

#### Test case 3
Scenario: Creation of a viewer package (DDV) with viewer information for the tables in two SIARD packages that are both deployed to a single database. The viewer package will be stored to be used with its corresponding AIP packages with database contents.

Areas: Queries, Use of BLOBs, Test of automated run with with xml.
```
$ ./createPackage.sh ~/dbdipview/testing/TestAndDemo3 \
                     ~/dbdipview/records/DIP0/ TestAndDemo3
```
Copy the packages into the DIP0 folder - usually contents of the AIP would be copied there.
```
$ cp ~/dbdipview/testing/TestAndDemo3/package/TestAndDemo3* \
     ~/dbdipview/records/DIP0/
$ cp ~/dbdipview/testing/TestAndDemo3/package/order* \
     ~/dbdipview/records/DIP0/
```
Now we start deployment with the administrator menu.

Method 1:
quick installation
```
$ php ~/dbdipview/admin/menu.php -p order_TestAndDemo3.xml
```
Method 2: 
Manual installation, mainly used for testing the packages step by step. Here: we have two SIARD files and a related DDV package.
```
$php ~/dbdipview/admin/menu.php -s
 dbDIPview administration tool 
 c  Show current configuration
 d  Enter database container name
 0  Create a database container
 1  (dbDIPview) Select a package
 p  (SIARD) Select a package
 s  (SIARD) Deploy selected package
 6  Activate access
```

### User Access
The entry point is the address http://yourHostName/dbdipview/login.htm where the user selects the desired access for one of the databases that we have just installed.

Generally, a user's redirection from the archive finding aid or ordering system to the dbDIPview server can be implemented in different ways:
* URL parameter is a unique target database id,
* URL parameters are database and schema names, or
* URL redirects to the selection menu.
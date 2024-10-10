### Deactivation of test and demo databases

First, undeploy the test and demo databases as we will deploy them later manually to demonstrate various details:
```
cd ~/dbdipview
./testing/run/run_all.sh -r
```

### Creation of a dbDIPview package
A database can be stored in a separate SIARD package and the dbDIPview package (DDV) stores the representation information. Or, an extended viewer package (DDV EXT) contains the database data (CSV) and the representation information. Or, CSV and SIARD files will be extracted from separate packages during database deployment. More package combinations are possible for single access, but this is a typical and most simple scenario:

* A viewer configuration package is created for a database. Nevertheless, it can be used with other databases with the same structure.
* To prepare a viewer, we create ```queries.xml```, and a configuration file ```list.xml```. Both files will be part of dbDIPview viewer package, aka DDV.

### Description of examples 
The regression test cases with prepared folder structure and viewer information are intended to test various package combinations and various features of the tool. Together with building and installing the packages, each test case tests and demonstrates some functionality. The databases can all be activated with a single command. To configure your own database viewer, check these examples to find the pieces you will need as examples.

The examples are available in folder ```testing```. More details about the test packages content are here: [Package-types](../Package-types). For real database content ingest projects, other folders will be used. For deployment, we will use the default folder as defined in configuration (```$DDV_DIR_PACKED```) , however each database will have its own subfolder (TAD2, TAD3, ...).

#### Test case 2
Scenario: Creation of an extended viewer package (DDV EXT) with database data and viewer information. There is no SIARD package involved, no packed SIARD files and no packed CSV files.

Functionalities: 
* use of queries, 
* report title/subtitle, 
* save the output as a CSV file, 
* external files as LOBs in the file system are displayed as thumbnails or links, 
* a test of various CSV input files, 
* subselect with parameters from the main search pane (drill-down),
* use of a VIEW, 
* database column descriptions are shown as infotip, 
* use of multiple-column view and pre-set default view. 

After examining the contents of the ```TestAndDemo2``` folder, you could try to modify the ```queries.xml```. Then you can validate the content:
```
php packager/createPackage.php -s testing/TestAndDemo2
```
Now we will build an extended viewer package (DDV EXT). It contains the data from the ```data``` folder and configuration information from the ```metadata``` folder. As a target folder (location for all deployment input files), we use ```records/DIP0/TAD2```:

```
php packager/createPackage.php -s testing/TestAndDemo2 -t records/DIP0/TAD2 -n TestAndDemo2
```
The order file for this example is already prepared and we copy it into the DIP0 folder:

```
cp testing/TestAndDemo2/package/order_TestAndDemo2.xml records/DIP0/TAD2/
```
Now we are ready to deploy the DDV EXT package with the administrator menu.

When we have automated order processing in place, at a certain stage, the content of the AIP is made available for deployment as a database DIP. Based on the actual reading room order a special configuration file should be created at this stage to enable quick installation with a single command, like in this example:

```
php admin/ordeploy.php -p TAD2/order_TestAndDemo2.xml
```
You may also choose to process the order via the menu ```-o``` option:
```
php admin/menu.php -o
 dbDIPview administration tool
 c  Show current configuration
 os (Order) select
 oi (Order) deploy
 od (Order) remove
 ...
```

#### Test case 3
Scenario: We have two SIARD files (one as a file, another as a file in a package) that are both deployed to a single database, and a viewer package (DDV) with viewer information to be used with this database content.

Functionalities:  
* a SIARD file and a package with a compressed SIARD file, 
* use of queries, 
* use of search, 
* dropdown search parameters, 
* examples of SQL code, 
* use of mandatory search parameters, 
* use of BLOBs with RTF, pdf, and tiff, 
* installing of more SIARD packages, 
* selection of SIARD installer (DBPTK or SDIARD Suite).

Examine the contents of the ```TestAndDemo3``` folder and then build the DDV package with representation information:

```
php packager/createPackage.php -s testing/TestAndDemo3 -t records/DIP0/TAD3 -n TestAndDemo3
```
Copy the packages into the DIP0 folder. Also, the SIARD packages are copied there.
```
cp testing/TestAndDemo3/package/TestAndDemo3* records/DIP0/TAD3/
cp testing/TestAndDemo3/package/order_TestAndDemo3.xml records/DIP0/TAD3/
```
Now we start manual deployment with the administrator menu, or perform a quick installation with order file:
```
php admin/ordeploy.php -p TAD3/order_TestAndDemo3.xml
```

#### Test case 4
Scenario: The SIARD package contains only the structure of the database. The tables content is in a separate package with compressed CSV files. A DDV package holds representation information.

Functionalities: 
* a SIARD file  which contains only the database structure, 
* a package with a compressed CSV files, 
* redaction. 

We create a DDV package with option ```-a``` because the CSV files are mentioned in ```list.xml``` but not present in the package:
```
php packager/createPackage.php -s testing/TestAndDemo4 -t records/DIP0/TAD4 -n TestAndDemo3 -a -y
```
The warning will be shown that the CSV files are missing and the presence of the required files cannot be checked, not to mention the typos in file names. If you want to skip this warning, copy the files in the ```data``` folder. Because of ```-a``` option they will not be packed in the package (because we want to have them in a separate external package).

As an alternative, the validation can also be done with this command:
```
php packager/createPackage.php -s testing/TestAndDemo4
```

Before the activation, we can choose the redaction. The we perform a quick installation with an order file:
```
php admin/ordeploy.php -p TAD4/order_TestAndDemo4.xml
```

#### Test case 5
Scenario: Similar to the previous test case 4. Let's assume the AIP as our source of the packages is stored on the WORM device. Later we decide to update the viewer information. We do not change the original AIP, and we create a DDV package with updated queries. We also add a VIEW to be used with our new queries.

Functionalities: 
* combinations of packages, 
* SIARD file with database structure, the tables are stored as CSV files in an DDV EXT package, 
* introducing of an additional DDV package with updated viewer configuration.

Examine the contents of the ```TestAndDemo5``` folder and then build the DDV package with representation information. Follow the same steps as in previous test cases. Installation with order file:
```
php admin/ordeploy.php -p TAD5/order_TestAndDemo5.xml
```

#### Test case 6
Scenario: A database is already up and running as a result of separate installation (in our case TestAndDemo4). We just want to use a separate access package (DDV) with a different set of queries.

Functionalities: 
* more combinations of packages,
* main query and subqueries without SQL allow for better formatting of the output report (with title and subtitle text).

Examine the contents of the ```TestAndDemo6``` folder and then build the DDV package with representation information. Follow the same steps as in previous test cases. Installation with order file:
```
php admin/ordeploy.php -p TAD6/order_TestAndDemo6.xml
```

### Use of menu options
Generally, we will work with order files and ```ordeploy.php``` utility. However, it is possible to use ```menu.php``` options to get a better understanding of the deployment process. The administration menu allows us to do step-by-step operations like:
* Define the target database.
* Select the desired package to be deployed.
* Restore the database content (using the SIARD package or CSV, or a dedicated external tool). 
* Unpack and activate the corresponding dbDIPview viewer package (DDV or DDV EXT). 

We execute the menu options following the desired workflow. Different package types and workflows are possible. Available workflows:
```
php admin/menu.php -h
Usage: php menu.php [OPTIONS]
   -o         order workflow
   -e         extended DDV package workflow
   -s         SIARD workflow
   -d         debug mode
   ...
```
All available options can be shown with option -a:
```
php admin/menu.php -a
```
Manual installation is usually used for testing the new packages step by step. In the stage of preparing a new package, it is convenient to have some control and feedback for each step. If redaction is enabled (as is the case in this example), we can trigger it before activating access. Extended package (as in TestAndDemo2):
```
php admin/menu.php -e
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

Manual installation for the case where we have two SIARD files and a related DDV package (as in TestAndDemo3). We execute all these steps in a sequence. Note that we need to select and install each SIARD package. We have to choose to select the SIARD installer, however, the test cases are tested with DBPTK. But first, a dbDIPview package has to be selected as it keeps the information about which schemas need to be granted access rights. And the same package is also used for access activation.
```
php admin/menu.php -s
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
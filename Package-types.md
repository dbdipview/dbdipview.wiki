In order to install and access an archived database, at least one package needs to be selected and installed, i.e. an EXT DDV package. However, the typical use would consist of a SIARD and a DDV package. Different combinations as sets are possible, as shown below. For example, you may want to combine different parts of a larger database, replace a viewer, add redaction, etc. 

| Set 1 | Set 2 | Set 3     | etc. |   
| ------| ------- | --------| ---- |
| SIARD | EXT DDV | SIARD   |      | 
| DDV   |         | SIARD   |      |  
|       |         | EXT DDV |      |  
|       |         | EXT DDV |      |  
|       |         | DDV     |      |  

More packages can be used together in a combination to create a database Dissemination Information Package (DIP). In the production process, we will most probably use the Order XML configuration file with complete information about the set. In other cases, the administrator might decide to select the packages manually in the administration menu. We define the target database name at installation, but schema names are used with the queries and are therefore fixed and are part of structure definitions. Thus, more instances of a database (DB) can be installed on the same server.

#### Package type: SIARD  
* File extension: .siard  
* The number of packages: 0..N  
A SIARD package can also be combined with other packages, but at least a DDV or EXT DDV must be available with the viewer.  
* Contains:  
database structure  
(optional) table data  
* Created by: SIARD tools (e.g., DBPTK, SIARD Suite)  

#### Package type: DDV (dbDIPview viewer package) 
* File extension: .zip  
* Number of packages: 0..1  
This package is not mandatory with EXT DDV packages. With ore or more EXT DDV packages, if present, DDV viewer configuration will override the one from the EXT DDV packages  
* Contains:  
schema information (for enabling access to schemas from SIARD file)  
(optional) views  
(optional) redacting information  
viewer information (for SIARD or EXT DDV based databases)  
* Created by: dbDIPview administrator (see createPackage.php)  

#### Package type: EXT DDV (extended dbDIPview package)
* File extension: .tar.gz  
* The number of packages: 0..N  
This package is not needed with a pair consisting of SIARD and DDV packages. It can be the only package (with database and viewer), or appears in combination with other packages. If there are more EXT DDV packages, the last one is used for activation. 
* Contains:  
(optional) database structure (tables and views)  
(optional) table data (e.g., if there is no SIARD available, or it would be too large)  
(optional) external files (LOBs)  
(optional) redacting information  
(optional) viewer information (needed if there is no DDV package)  
* Created by: dbDIPview administrator (see createPackage.php)  

#### Some examples of combinations:
The typical scenario is the one with a pair consisting of SIARD and DDV, but there may be a need for some other scenario as well. The self-explanatory examples are in the test suite. 

| Package combination | Example  |
| ------------------- | -------- |
| EXT DDV (DB content, viewer)                                        | TestAndDemo2 |  
| EXT DDV (DB content, viewer) + DDV (updated viewer)                 |              |  
| SIARD (DB content) + EXT DDV (e.g. with external files, viewer)     |              |
| SIARD (DB content) + DDV (viewer)                                   |              |  
| More SIARD packages + DDV (viewer)                                  | TestAndDemo3 |  
| SIARD (empty DB) + EXT DDV (DB content, viewer)                     | TestAndDemo4 |  
| SIARD (empty DB) + EXT DDV (DB content, viewer) + DDV (with updated viewer) | TestAndDemo5 |  
| DB already deployed + DDV (viewer)                                  | TestAndDemo6 |  
    
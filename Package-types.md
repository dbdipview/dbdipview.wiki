More packages can be used together in a combination to create a database Dissemination Information Package (DIP). The typical use would consist of a SIARD and a DDV package, but different combinations are possible, as shown below. In the process, we can use the Order XML configuration file, or select the packages manually in the administration menu. We define the target database name at installation, but schema names are fixed and are part of structure definitions. Thus, more instances of a database (DB) can be installed on the same server.

#### Package type: SIARD
* File extension: .siard
* The number of packages:  
0 (not needed if EXT DDV with CSV as an alternative)  
N (combined with other packages)   
* Contains:  
database structure  
(optional) table data
* Created by: SIARD tools (e.g., DBPTK, SIARD Suite)

#### Package type: DDV - dbDIPview viewer package 
* File extension: .zip  
* Number of packages:  
0 (not needed with EXT DDV packages and the last EXT DDV package is used for activation)  
1 (mandatory with SIARD)  
1 (optional with EXT DDV, if present, DDV viewer configuration will override the one from the EXT DDV package)  
* Contains:  
schema information (for enabling access to schemas from SIARD file)  
(optional) redacting information, views  
viewer information (for SIARD or EXT DDV based databases)
* Created by: dbDIPview administrator 

#### Package type: EXT DDV - extended dbDIPview package
* File extension: .tar.gz  
* The number of packages:  
0 (not needed with a pair consisting of SIARD and DDV packages)  
N (as the only package, or in combination with other packages) 
* Contains:  
(optional) database structure (tables an1. d views)  
(optional) table data (e.g., if there is no SIARD available, or it would be too large)  
(optional) external files (LOBs)  
(optional) redacting information 
(optional) viewer information (needed if there is no DDV package)
* Created by: dbDIPview administrator 

#### Some examples of combinations:
The typical scenario is the one with a pair consisting of SIARD and DDV, but there may be a need for some other scenario as well. More examples are in the test suite. 

| Package combination   | Example  |
| ------------- | ------------ |
| EXT DDV (contains DB content and viewer)                            | TestAndDemo2 |  
| EXT DDV (DB content, viewer) + DDV (updated viewer)                 |  |  
| SIARD (DB content) + EXT DDV (e.g. with external files, viewer)     |  |
| SIARD (DB content) + DDV (viewer)                                   |  |  
| More SIARD packages + DDV (viewer)                                  | TestAndDemo3 |  
| SIARD (empty DB) + EXT DDV (table content, viewer)                  | TestAndDemo4 |  
| SIARD (empty DB) + EXT DDV (table content, viewer) + DDV (with updated viewer) | TestAndDemo5 |  
| DB already deployed + DDV (viewer)                                  | TestAndDemo6 |  
    
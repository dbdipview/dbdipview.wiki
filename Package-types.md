More packages can be used together in a combination to create a database Dissemination Information Package (DIP). The typical use would consist of a SIARD and a DDV package, but different combinations are possible, as shown below. In the process, we can use the Order XML configuration file, or select the packages manually in the administration menu. We define the target database name at installation, but schema names are fixed and are part of structure definitions.

#### Package type: SIARD
* File extension:  
.siard
* The number of packages:  
0 (not needed if EXT DDV is used for database data)  
N (combined with other packages)   
* Contains:  
table structure  
(optional) table data
* Created by: SIARD tools (e.g., DBPTK, SIARD Suite)

#### Package type: EXT DDV - extended dbDIPview package
* File extension:  
.tar.gz  
* The number of packages:  
0 (not needed with a pair consisting of SIARD and DDV packages)  
N (as the only package, or in combination with other packages) 
* Contains:  
(optional) table structure  
(optional) table data (e.g., if there is no SIARD available, or it would be too large)  
(optional) external files (LOBs)  
(optional) redacting information, views  
(optional) viewer information (needed if there is no DDV package)
* Created by:  
dbDIPview administrator 

#### Package type: DDV - dbDIPview viewer package 
* File extension:  
.zip  
* Number of packages:  
0 (not needed with EXT DDV packages and the last EXT DDV package is used for activation)  
1 (when accompanying SIARD, also, if present, DDV viewer configuration will override the one from the EXT DDV package)  
* Contains:  
schema information (for enabling access to schemas from SIARD file)  
(optional) redacting information, views  
viewer information (for SIARD or EXT DDV based databases)
* Created by:  
dbDIPview administrator 

#### Some examples of combinations:
The typical scenario is the one with SIARD + DDV, but there may be a need for some other as well.  

| Package   | TestAndDemo  |
| ------------- | ------------ |
| EXT DDV (contains db content and viewer)                            | TestAndDemo2 |  
| EXT DDV (db content, viewer) + DDV (updated viewer)                 |  |  
| SIARD (db content) + EXT DDV (e.g. with external files, viewer)     |  |
| SIARD (db content) + DDV (viewer)                                   |  |  
| More SIARD packages + DDV (viewer)                                  | TestAndDemo3 |  
| SIARD (empty db) + EXT DDV (table content, viewer)                  | TestAndDemo4 |  
| same as previous line + DDV (with updated viewer)                   | TestAndDemo5 |  
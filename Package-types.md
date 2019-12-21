More packages can be used together in a combination to create a database Dissemination Information Package (DIP). The typical use would consist of a SIARD and a DDV package, but different combinations are possible, as shown below. In the process, we can use the Order XML configuration file, or select the packages manually in the administration menu. We define the target database name at installation, but schema names are fixed and are part of structure definitions.

#### Package type: SIARD
* File extension:  
.siard
* Number of packages:  
0 (not needed if EXT DDV is used for database data)  
N (alone or in combination with EXT DDV)   
* Contains:  
table structure  
(optional) table data
* Created by: SIARD tools (e.g. DBPTK, SIARD Suite)

#### Package type: EXT DDV - extended dbDIPview package
* File extension:  
.tar.gz  
* Number of packages:  
0 (not needed with SIARD and DDV pair)  
N (alone or in combination with SIARD or DDV) 
* Contains:  
(optional) table structure  
(optional) table data (e.g. if there is no SIARD available, or it would be too large)  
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
1 (when accompanying SIARD, or if present the viewer configuration will override the one from EXT DDV package)  
* Contains:  
schema information (for enabling access to schemas from SIARD file)  
(optional) redacting information, views  
viewer information (for SIARD or EXT DDV based databases)
* Created by:  
dbDIPview administrator 

#### Some examples of combinations:
The first scenario is a typical one, but there may be a need for some other as well.  

| Description   | TestAndDemo  |
| ------------- | ------------ |
| EXT DDV package (contains everything)                                                 | TestAndDemo2 |  
| EXT DDV package (contains everything) + DDV package (contains updated viewer)         |  |  
| SIARD package + EXT DDV package (e.g. with external files)                            |  
| SIARD package + DDV package (with viewer info)                                        |  |  
| More SIARD packages + DDV package (with viewer info)                                  | TestAndDemo3 |  
| SIARD package (configuration only) + EXT DDV package (with table contents and viewer) | TestAndDemo4 |  
| same as previous line + DDV (with updated viewer)                                    | TestAndDemo5 |  
More packages can be prepared and used together in a combination in order to create a database Dissemination Information Package (DIP). In the process, we can use the Order XML configuration file, or select the packages manually in the administration menu. The target database name is defined at installation, but schema names are fixed and are part of structure definitions.

#### Package type: SIARD
* File extension: .siard
* The number of packages:  
0..N  
* Contains:  
table structure  
optional: table data  

#### Package type: EXT DDV - extended dbDIPview package
* File extension: .tar.gz  
* The number of packages:
0..N  
* Contains:  
optional: table structure  
optional: table data (e.g. if there is no SIARD available, or it would be too large)  
optional: external files (LOBs)  
optional: viewer information (needed if there is no DDV package)  

#### Package type: DDV - dbDIPview viewer package 
* File extension: .zip  
* The number of packages:  
1 (when accompanying SIARD, or if present the viewer configuration will override the one from EXT DDV package)  
0 (not needed with EXT DDV packages and the last EXT DDV package is used for activation)  
* Contains:  
schema information (for enabling access to schemas from SIARD file)  
optional: redacting information  
viewer information (for SIARD or EXT DDV based databases)  

#### Some examples of combinations:
* SIARD package + DDV package (with viewer info)
* EXT DDV package (contains everything)
* EXT DDV package (contains everything) + DDV package (contains latest viewer)
* SIARD package + EXT DDV package (e.g. with external files)
* EXT DDV package (including external files) (see TestAndDemo2)
* Two SIARD packages + DDV package (see TestAndDemo3)
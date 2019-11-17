More packages can be prepared and used together in a combination in order to create a database Dissemination Information Package (DIP). In the process, we can use the Order XML configuration file, or select the packages manually in the administration menu. The target database name is defined at installation, but schema names are fixed and are part of structure definitions.

#### Package type: SIARD
* file extension: .siard
* the number of packages:  
0..N  
* contains:  
table structure  
optional: table data  

#### Package type: EXT DDV - extended dbDIPview package
* file extension: .tar.gz  
* the number of packages:
0..N  
* contains:  
optional: table structure  
optional: table data (e.g. if there is no SIARD available, or it would be too large)  
optional: external files (LOBs)  
optional: viewer information (needed if there is no DDV package)  

#### Package type: DDV - dbDIPview viewer package 
* file extension: .zip  
* the number of packages:  
1 (when accompanying SIARD, or if present the viewer configuration will override the one from EXT DDV package)  
0 (not needed with EXT DDV packages and the last EXT DDV package is used for activation)  
* contains:  
schema information (for enabling access to schemas from SIARD file)  
optional: redacting information  
viewer information (for SIARD or EXT DDV based databases)  

#### Some examples of combinations:
* SIARD package + DDV package (with viewer info)
* EXT DDV package (contains everything)
* EXT DDV package (contains everything) + DDV package (contains latest viewer)
* SIARD package + EXT DDV package (with external files)
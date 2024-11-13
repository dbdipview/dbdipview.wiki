# dbDIPview - a database DIP viewer

dbDIPview provides parallel access to multiple archived databases for non-technical end-users in the archival reading room. It is a complete solution that deals with 

- creation and storing representation information that supplements original data packages
- automatic deployment of multiple database packages (data objects)
- unified rendering mechanism to access the databases via a browser menu with report selection and search screen for a selected database that mimics the original application. 

![](https://github.com/dbdipview/dbdipview/blob/master/docs/images/Description1.png)

In the pre-ingest phase before exporting data from the original environment into the archival format, we do not need to make any modifications to the data  (e.g. de-normalization, creating additional views). Thus we preserve original data integrity. 

During ingest by the archives, an expert needs to validate the database package. As part of this Quality Assurance process, the queries are prepared that show the content of the tables, as instructed by the creator. The queries are written in pure (portable) SQL and stored in an XML file. The results of the queries (i. e. reports) serve as proof that the information is complete, well-understood, and described for the archival use. 

When the SIP is finally accepted, the queries are stored in long-term storage as an Representation Information Package package for a related database AIP and thus enable future users to search the database using (parameterized) menus and searches. 

When an end-user requests access, the archivist deploys the archived database and the access package. Now the user can use a menu to access the information without the assistance of an expert.  

## The Problem Statement and Motivation
The goal of long-term preservation of databases is to preserve their structure and content to keep them available permanently, as described by the Open Archival Information System (OAIS) reference model and ISO/TR 18492. We cannot rely on original applications, as their maintenance would become an impossible task for a longer period. Fortunately, some tools enable us to archive this kind of content.

Apart from preserving the data, there is also a need to provide user-friendly access to the preserved information. The simple way is to study the (archived) documentation and then use a database management tool to execute appropriate queries. For an archival reading room, this is a difficult task because a technical expert must be available to assist the user, but even this might not guarantee an appropriate interpretation of data.
 
One of the alternative solutions is to store these queries in a way that enables the user to execute them in a generic application. The ideal system would be technology independent, simple, understandable, and with a long-expected usability time. 

## The Concept
### Preparation
* The creator (or maintainer) exports data from the database (as SIARD or CSV or combined) and creates a Submission Information Package (SIP).
* When the archives receive a SIP with database content, the archivist defines the typical use of the data by the future user. As a starting point, information from the creator is combined with available documentation.
* The archivist prepares the SQL queries as part of the validation of the content in the package. The queries are stored in an XML file, together with other settings. In the process, the quality and usability of the data are tested.
* If applicable, the archivist may create an additional SQL script to be executed when redaction of specific table columns will be needed during deployment, or if VIEWs need to be created.
* Finally, the archivist creates an additional Representation Information Package with information on how to deploy and access the data. Both packages (content package and representation package) are referring to the same schemas. 
* When acceptance testing is completed, the packages are stored for future use.
### Use
* In a reading room environment, we use AIP content to restore the database by deploying the database preservation package to a database management system (DBMS).
* We now activate the viewer Representation Information Package. More than one database can be activated and handled by the same tool in a DBMS and users can simply select the target database in a drop-down menu.
* As a consequence, the user gets access to a list of configured reports for a selected database. For each report, a menu is available where search terms can be entered in different forms and combinations (basic AND, OR, NOT). Also, drop-down menus with table data can be used with the possibility of multiple selections, as well as inline help for a specific input field. 
* In the results pane, for a single report output of one or more different queries is displayed, and each is preceded by a title and a subtitle (or short explanation text). Users may sort the lines based on a selected column, and columns may also be removed. It is possible to link a column value as a parameter to another report. The data can be exported as a CSV file for further analysis and graphical representation in a spreadsheet program.

## The Benefits
* The quality of ingested data in the SIP is tested during the pre-ingest and ingest process when we prepare the rendering information
* Separation of data objects and information about how to access and render the database
* After the ingest, no further database expert involvement is needed for future use of the content because the tool is archival personnel friendly and allows unattended deployment
* The configurable interface enables mimicking the reporting part of the original application
* Links to external files (LOBs) are possible from column data
* Table content and external files can be added to existing DIP, thus eliminating the need for redeployment o huge DIPs.
* Database restoration can be done from SIARD files (via external tools SIARD Suite or DBPTK) or packages with CSV files or combined
* Data objects for database restoration (SIARD and CSV files and LOB packages) can be separate files or in content of some packages; thus there is no need to extract AIP content before database deployment is triggered 
* Redaction of database tables can be configured as part of representation information to be carried out during deployment
* Preconfigured end-user friendly browser user interface
* The end-user can download the result of a query as a CSV file
* It is possible to combine and link the results, i.e., jump from one report to another one with detailed information
* Database column descriptions are shown as infotip
* Minimized external dependencies approach promotes maintainability, technical robustness, and supportability for long-term use
* PHP code simplifies security audit if it is requested before deployment into the archival environment
* Accessibility for visually impaired users
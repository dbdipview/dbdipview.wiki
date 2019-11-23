# dbDIPview

dbDIPview provides parallel access to multiple archived databases for non-technical end-users. It offers a way to configure and store access information based on queries, written in pure (portable) SQL and stored in XML. It deals with 

- representation information 
- automatic deployment of database packages (data objects) and related access packages 
- access mechanism to the database via a browser menu with report selection and search screen for a selected database that mimics the original application. 

Before export from the original environment into SIARD format is started, no modification of the data is needed (de-normalization, additional views, etc.). This is important when we want to maintain data integrity. As for the next step, when a database package is being ingested by the archives, an expert needs to validate it. During the process, queries are manually prepared to show the content of tables, and also serve as proof that the information is well understood and described in the archives. The queries are stored in long-term storage as an access package for a related database AIP and thus enable future users to search the database using typical (parameterized) searches. Finally, when access is requested by an end-user, the archivist deploys the archived database and the access package. Now the user can use a menu to access the information without the assistance of an expert.  


## The Problem Statement and Motivation
The goal of long term preservation of databases is to preserve their structure and content with the objective of keeping them available permanently, as described by the Open Archival Information System (OAIS) reference model. Here, we cannot rely on original applications, as their maintenance would become an impossible task throughout a longer period. Fortunately, there are tools that enable us to archive this kind of content.

Apart from preserving the data, there is also a need to provide user-friendly access to the preserved information. The simple way is to study the (archived) documentation and then use a database management tool to execute appropriate queries. For an archival reading room, this is a difficult task because a technical expert must be available to assist the user.
 
One of the alternative solutions is to store these queries in a way that will enable the user to execute them in a generic application. The ideal system would be technology independent, simple, understandable and with a long-expected usability time. 

## The Concept
### Preparation
* Export data from the database and create a preservation package. This is usually done by the creator (or maintainer).
* When database content is delivered to the archives as a Submission Information Package (SIP), the typical goal and use of the data by the future user will be defined. As a starting point here use the information from the creator combined with available documentation.
* Prepare the SQL queries as part of the validation of the content in the package. In the process, we test the quality and usability of the data when they are received in the archives. The queries are stored in an XML file, together with other settings.
* If applicable, create an additional SQL script to redact certain table columns during deployment.
* Create an additional access package with information on how to access the data. Both packages are referring to the same schemas. 
* When acceptance testing is completed, the packages are stored for future use - with no need for involvement of a database expert.
### Use
* In a reading room environment, use AIP content and restore the database by deploying the database preservation package to a database management system (DBMS).
* Activate the viewer package with representation information. More than one database can be activated and handled by the same tool in a DBMS - users can simply select the target database.
* As a consequence, the user gets access to a list of configured reports for a selected database. For each report a menu is available where search terms can be entered in different forms and combinations (basic AND, OR, NOT). Also, drop-down menus with table data can be used with the possibility of multiple selections, as well as inline help for a specific input field. 
* In the results pane, for a single report output of one or more different queries is displayed, and each is preceded by a title and a subtitle (or short explanation text). Users may sort the lines based on a selected column and columns may also be removed. It is possible to link a column value as a parameter to another report. The data can be exported as a CSV file for further analysis and graphical representation in a spreadsheet program.

## The Benefits
* PHP code of the viewer module can be modified if the technology changes
* Simple technology minimizes the dependencies and increases technical robustness and supportability for long-term use
* PHP code simplifies security audit
* The quality of the ingested data can be tested during the ingest process
* No further expert involvement is needed for future use of the content
* Configurable interface enables mimicking the reporting part of the original application
* Archival personnel friendly with the possibility of unattended deployment
* End-user friendly browser user interface
* Result of a query can be downloaded as a CSV file
* It is possible to combine and link the results (i.e. jump from one report to another one with detailed information)
* Links to external files are possible from column data
* Database restoration using SIARD format is possible with the tool
* Restoration using CSV content and/or referenced computer files is also possible as an alternative (here the content and access information can be in the same package)
* Redaction of database tables can be configured as part of representation information to be carried out as part of a deployment  
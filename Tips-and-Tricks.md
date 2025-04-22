### How do I write the queries?
The tool `tools/configPrep` creates the initial version of metadata folder files of a dbDIPview package (`queries.xml`, `list.xml`, `createdb.sql`, and `createdb01.xml`). Also menus, initial reports and control reports are generated automaticall. These initial versions of the files need to be reviewed and manually improved. The files can be used immediately for creation of the package.

The input can be one or more SIARD files, or a spreadsheet file with tables descriptions and other information. In the scenario with SIARD format, a spreadsheet configuration file is also generated during the process. Now, we manually improve this configuration file (e.g. remove columns to be displayed, or add search parameters and dictionaries) and re-run the program and select this file as an input. This last step is repeated more times until we are satisfied with the enhanced configuration files will be created. See `in_demo` folder for two examples. Each sheet is a base for creation of one main report (e.g. show all IDs) and a detailed report (about selected ID) with more sub-reports for the same object (e.g. ID).

In the next stage we will edit configuration files. We will improve the `queries.xml` file by removing unnecessary reports and adding new reports. The file can be tested and modified in live (folder `dbdipview/www/data`) with needed improvements. 

- Edit the queries file in the data `www/data` folder and check them immediately. You can get the queries from the original database environment or use a query builder. Imitate the original application or work on what is expected use in the future.
- Use double-quote characters for the database objects to prevent any ambiguity.
- Compare the results with the original application, and let the original user (the creator) test your work.
- Do not forget to copy the queries from `www/data` before you uninstall that database. 
- When typing commands in `menu.php` becomes time-consuming, create an `order.xml` file `ordeploy.php` instead.
- Do not forget to check out the Test and Demo examples!

### DIPp incremental update

It's possible to upload data to an existing, deployed database. This is necessary in several situations, such as:
 * **Disk space constraints:** 
The server may have limited disk space, making full re-deployment impractical.
 * **Periodic data updates:** 
New records may be received periodically from the data creator (e.g., as CSV files and attachments). 

While recreating the entire DDV package is an option (updating the `list.xml` file and adding the new CSV and attachment files), it's often inefficient, especially for large databases. In some scenarios, we are getting additional records from the creator for the same database. It's crucial that the structure of the new CSV data is consistent with the existing configuration. When exporting new data from the source system, ensure that only new records are included. To avoid deleting and redeploying the entire DIPp from a new AIP, we can incrementally deploy only the new data. Use a descriptive SUFFIX (e.g., `001`, `_2007`) to identify the update package. The following steps outline the incremental deployment process.

- The database is already deployed and is running; or we created an empty DDV package that has been used to deploy the empty database
- Create additional xml file, e.g. `list_1969-1972.xml`, set only elements with new content, i.e. tables and bfiles 
- Copy it into the folder of the existing activated package, 
  `dbdipview/records/DIP0unpacked/<viewer>/metadata` 
- Copy data files (CSV files and compressed attachments),  e.g. `invoices_1969-1972.csv`, to 
  `dbdipview/records/DIP0unpacked/<viewer>/data` 
- Run `php admin/menu.php -L`
- Select existing container and (deployed) package name 
- Continue with option A to add new content - you will be prompted to select the additional list xml file to be used 
- Additional content will now be added to the existing database container 
- The files from `dbdipview/records/DIP0unpacked/<viewer>/data` can now be deleted because we do not need them any more

In this scenario the order file will keep the configuration only for the first version of the database and any additional content will be deployed as described above. If the content of additional `list` files is added to the `list.xml`, the ext DDV package can also be rebuilt with complete content. 
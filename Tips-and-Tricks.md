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
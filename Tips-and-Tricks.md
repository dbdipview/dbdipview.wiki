### How do I write the queries?
The tool `excel2queries.py` can be used that will create the initial version of `queries.xml`. This can be deployed immediately and then tested and modified in live (`dbdipview/www/data`) with needed improvements. In this scenario, the tables descriptions and other information need to be available in a spreadsheet file. Menus and reports are generated automatically, but manual intervention is needed.

As an alternative, the long (manual) process is the following. First, create a package (DDV or EXT DDV) with a template `queries.xml` file and deploy it. The first report that lists all the tables is already ready for use. 
- Now edit the queries file in the data `www/data` folder and check them immediately. You can get the queries from the original database environment or use a query builder. Imitate the original application or work on what is expected use in the future.
- Use double-quote characters for the database objects to prevent any ambiguity. Start with simple SELECT * FROM ...
- First, get the output that you want, and then decide which fields will be used for search criteria.
- Compare the results with the original application, and let the original user (the creator) test your work.
- Note that the same package with representation information can be used with different data packages if they have the same structure. 
- Do not forget to copy the queries from `www/data` before you uninstall that database. 
- When typing commands in `menu.php` becomes time-consuming, create an `order.xml` file.
- Do not forget to check the Test and Demo examples!

### DIPp incremental update

In some scenarios, we are getting additional records from the creator for the same database. For example, we are receiving CSV files periodically. Then, we can create a new ext DDV package, or update the existing one. In the latter case, the main change would be in the `list.xml` file, where we add lines with new CSV and attachments files. The structure of the CSV data should not differ from the previous CSV files. When we create them from the original system we need to take care that only new data are exported.

In case there is a huge DIPp up and running, we might not want to delete it and re-deploy the packages from the new AIP. Fortunately, it is possible to incrementally deploy the new data only. Follow these simple steps: 

- create an additional xml file, e. g. `list001.xml`, use only elements with new content, i. e. tables and bfiles 
- copy this file into the folder of the existing activated package, e. g.  
  `dbdipview/records/DIP0unpacked/<viewer>/metadata` 
- copy data files (CSV files and compressed attachments) to  
  `dbdipview/records/DIP0unpacked/<viewer>/data` 
- execute `menu.php -L`, this option will allow you to select the additional list file and deploy the new data  
- select an existing container and (deployed) package name 
- continue with command A to add new content - you will be prompted to select the additional xml file to be used 
- additional content will now be added to the existing database container 
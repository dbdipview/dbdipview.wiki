### How do I write the queries?
First, create a package (DDV or EXT DDV) with a dummy `queries.xml` file and deploy it. The first report that lists all the tables is already ready for use. 
- Now edit the queries file in the data `www/data` folder and check them immediately. You can get the queries from the original database environment or use a query builder. Imitate the original application or work on what is expected use in the future.
- Use double-quote characters for the database objects to prevent any ambiguity. Start with simple SELECT * FROM ...
- First, get the output that you want, and then decide which fields will be used for search criteria.
- Compare the results with the original application, and let the original user (the creator) test your work.
- Note that the same package with representation information can be used with different data packages if they have the same structure. 
- Do not forget to copy the queries from `www/data` before you uninstall that database. 
- When typing command in `menu.php` becomes time consuming, create an `order.xml` file.
- Do not forget to check the the Test and Demo examples!

### DIPp incremental update

In some scenarios, we are getting additional records from the creator for the same database. For example, we receive CSV files and attachments for every calendar year. Then, we can create a new ext DDV package, or update the existing one. In later case, the main change would be in the `list.txt` file, where we add lines with new CSV and attachments files. The structure of the CSV data should not differ from the previous CSV files. When we create them from the original system we need to take care that only new data are exported.

In case there is a huge DIPp up and running, we might not want to delete it and re-deploy the packages from new AIP. Fortunatley, it is possible to incrementally deploy the new data only. Follow these simple steps: 

- create `list001.txt `
  Instead of 001, you can use your naming convention; allowed content are lines starting with keywords TABLE or BFILES
- copy this file into the folder of the existing activated package, e.g. 
  `dbdipview/records/DIP0unpacked/<viewer>/metadata`
- copy data files (CSV files and compressed attachments) to 
  `dbdipview/records/DIP0unpacked/<viewer>/data`
- execute `menu.php` with an option that will allow you to select the additional list file and deploy the new data
  `php menu.php -L`
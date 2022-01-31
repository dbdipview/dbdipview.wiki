# DIPp incremental update

In some real-life scenarios, we get additional records from the creator for the same database. For example, CSV files and attachments for every calendar year. Then, we can create a new ext DDV package, or update the existing one. In later case, the main change would be in the list.txt files, where we add lines with new CSV and attachments files. 

We may already have a huge DIPp up and running and do not want to delete it and re-deploy the packages. It is possible to deploy the new data only. 

The steps to update DIPp: 

- create list001.txt 
  Instead of 001, you can use your naming convention. Only lines starting with keywords TABLE or BFILES are allowed. 

- copy this file into the folder of the existing activated package, e.g. 
  `dbdipview/records/DIP0unpacked/<viewer>/metadata `

- copy data files (CSV files and compressed attachments) to 
  `dbdipview/records/DIP0unpacked/<viewer>/data `

- execute menu.php with an option that will allow you to select the additional list file and deploy the new data 
  `php menu.php -l `

The structure of the CSV data should not differ from the previous CSV files. When we create them from the original system we need to take care that only new data are exported.
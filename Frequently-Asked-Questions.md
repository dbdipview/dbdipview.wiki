### Long term compatibility
The code does not depend on any special framework and a minimalist approach was pursued. The danger is in stored database queries – they should be free of any SQL dialect to minimize compatibility issues.

### How do I write the queries?
First, create a package (DDV or EXT DDV) with a dummy queries.xml file and install the database. Now edit the queries file in the data www/data folder and you can check them immediately. You can get the queries from the original database environment or use a query builder. Figure out what is expected use in the far future. Use double-quote characters for the database objects to prevent any ambiguity. First, get the output that you want, and then decide which fields could be used for search criteria. The same search criteria are propagated to more queries as part of a report. Additionally, drill-down is possible from a column value to another report. Note that the same package with representation information can be used with different data packages if they have the same structure. Do not forget to copy the queries from www/data before you delete that file.

### Is there a debug mode?
In the access module, the issues with errors in your SQL statements and configuration settings (queries.xml) can easily be resolved in debug mode. It has to be activated before the database is selected (e.g. http://server/dbdipview/login.htm?debug=123). The value for the debug parameter can be changed in the www/config.txt file. Command-line utilities also have a debug option for more detailed output. 
 
### Why not use de-normalized tables?
They could be created in the original material – as long as you are comfortable with doing any changes in the original! Nevertheless, additional VIEWs can be created as part of the package configuration, and JOINs are used in the queries.

### Is there any graphical reporting capability?
No. Data analysis and graphical rendering need to be done by some other tool if we need them. But so far we can verify the ingested database and check our basic understanding of its structure and content using the typical queries, including the rendering of LOB objects. This is sufficient to provide access for many use-cases. 

### Is there any access control?
All databases that have been activated as "public" are shown in the database selection menu. To access a non-public database, a user must obtain a direct link with the correct token for the database, e.g. http://server/dbdipview/login.htm?c=c5fb27ecea11c5. The access parameter and the token for a database are stored in www/data/config.json file as values for the keys "access" and "token" and can be changed according to your reading room policies.

### What can be customized?
admin/configa.txt 
> some initial system configuration  
> (paths, usernames/passwords)

www/config.txt
> some initial system configuration  
> debug mode code  
> default height of menu frame with available reports in pixels

www/confighdr.txt
> name of the institution or just any title

www/local   (optional files, see README.txt for instructions)
> mainVar.css -- color definitions (will override www/mainVar.css)  
> logo1.png -- will be displayed on the top left corner  
> logo2.png -- will be displayed at the centre  
> logo3.png -- will be displayed on the top right

### Why PostgreSQL?
A port to another database could be done. So far there has been no need for change and the server can be quickly installed from scratch.

### Is there any support available?
You can use the tool and contact the author in case of any questions.
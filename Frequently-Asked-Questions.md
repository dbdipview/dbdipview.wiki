### Long-term compatibility
The code does not depend on any special framework and a minimalist approach was pursued. The danger is in stored database queries – they should be free of any SQL dialect to minimize compatibility issues.

### Is there a debug mode?
In the access module, the issues with errors in your SQL statements and configuration settings (queries.xml) can easily be resolved in debug mode. It has to be activated before the database is selected (e.g. http://server/dbdipview/login.htm?debug=123). The value for the debug parameter can be changed in the ```www/config.php``` file. Command-line utilities also have a debug option for more detailed output. 
 
### Why not use de-normalized tables?
They could be created in the original material – as long as you are comfortable with doing any changes in the original! Nevertheless, additional VIEWs can be created as part of the package configuration, and JOINs are used in the queries.

### Is there any graphical reporting capability?
No. Data analysis and graphical rendering need to be done by some other tool if we need them. But so far we can verify the ingested database and check our basic understanding of its structure and content using typical queries, including the rendering of LOB objects. This is sufficient to provide access for many use cases. 

### Is there any access control?
All databases that have been activated as "public" are shown in the database selection menu. To access a non-public database, a user must obtain a direct link with the correct token for the database, e.g. http://server/dbdipview/login.htm?c=c5fb27ecea11c5. The access parameter and the token for a database are stored in ```www/data/config.json``` file as values for the keys "access" and "token" and can be changed according to your reading room policies.

Set the loginModeLevel variable in ```www/config/confighdr.php``` to force access with the code.

### What are the possibilities for redaction?

If the ```redactdb.sql``` script is included as part of the package, it can be activated during the database setup. Set the attribute in the order XML file, or a special option in the menu. 

### What can be customized?
```admin/configa.php``` 
> some initial system configuration  
> (paths, usernames/passwords)

```www/config.php```
> some initial system configuration  
> debug mode code  
> default height of menu frame with available reports in pixels

```www/confighdr.php```
> database selection mode (via dropdown, database/container pair or code)  
> name of the institution or just any title
> alt text for logo images on the first page (needed by screen readers)

```www/local```   (optional files, see README.txt for instructions)
> mainVar.css -- color definitions (will override www/mainVar.css)  
> logo1.png -- will be displayed on the top left corner  
> logo2.png -- will be displayed at the centre  
> logo3.png -- will be displayed on the top right

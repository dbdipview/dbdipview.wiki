### Why PostgreSQL?
A port to another database could be done. So far there has been no need for change and the server can be quickly installed from scratch.

### Is there any support available?
You can use the tool and contact the author in case of some little question.

### Long term compatibility
The code does not depend on any special framework and a minimalist approach was pursued. The danger is in XML queries – they should be free of any SQL dialect to minimize compatibility issues.

### How do I write the queries?
Use a query builder, examples from the original application, or your own ingenuity. Figure out what a user in the far future might need. Use double-quote characters for the database objects to prevent any ambiguity. First, get the output that you want, and then decide which fields could be used for search criteria. The same search criteria are propagated to more queries as part of a report. Additionally, drill-down is possible from a column value to another report. Note that the same package with representation information can be used with different data packages if they have the same structure.

### Why not use de-normalized tables?
They could be created in the original material – as long as you are comfortable with doing any changes in the original! Nevertheless, additional VIEWs can be created as part of the package configuration, and JOINs are used in the queries.

### Is there any graphical reporting capability?
No. Data analysis and graphical rendering need to be done by some other tool if we need them. But so far we can verify the ingested database and check our basic understanding of its structure and content using the typical queries, including the rendering of LOB objects. This is sufficient to provide access for many use-cases. 

The whole idea of SQM and this SQL-gen redesign shifts the perspective of SQL generation.  Currently, persisters generate various parts (fragments) of SQL statements to be built into larger parts and eventually into full SQL statements.  Many things control the building the full SQL statements currently; sometimes it is the persister itself, for basic load operations, save and delete operations, etc;  other times it is the query parser, or the Criteria translator.  But the "gatekeeper" is always the persister.

I think that using the persister as a "gatekeeper" is still going to happen.  However, the vocabulary it uses needs to change.  At the moment, the vocabulary is complete de-typed (the String fragments).  The switch will focus on making a more typed vocabulary.  

Without getting too much into it, SQM represents a unified view of a statement in terms of the domain/mapping model.  The process being discussed here is to convert (translate) that into a similar tree structure, but one representing the statement in terms of the SQL model.  Persisters play a number of roles here.  First, we care about the translation from a reference to the persister into a reference to one or more (joined) tables.  The plan is to group these referenced tables together as a `TableSpecificationGroup` linking together the persister reference and its indicated table references.  We will see later why it is useful to keep them together as a group.  Now, one thing I have not yet decided in this poc is whether to apply the notion of outer-join rendering specific to the Dialect, or whether that is a later phase (sql-ast -> sql) concern.  

Note that another aspect of this is to understand which attributes have been referenced in the query as well as any explicit TREAT statements as these affect the tables rendered here.

The second role is to handle properly qualifying any column references to be used.

The third role is to handle any filters, mapped where fragments, etc.  Note that it would be awesome for this process to understand the table that column references in these String fragments apply to and handle proper aliasing.  ATM the current support in 5.0 and earlier assume that these all refer to the class-specific root table.


TODO : EntityGraphs
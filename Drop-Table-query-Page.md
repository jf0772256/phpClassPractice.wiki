### This is how to implement the drop table through query builder:

**This is the PHP code to drop a table:**

 `$query = $qb->queryStart("drop")->ddlStatement("TABLE")->set_table_name("TableNameToDrop")->get_query_string();`

**The query Returned is:**

 `DROP TABLE IF EXISTS TableNameToDrop`

As with many functions here this function accepts an array of table names as well; If you have references tables are ordered from array[0] to array[n].

**This is the PHP code to drop an array of tables:**

 `$query = $qb->queryStart("drop")->ddlStatement("TABLE")->set_table_name(["TableNameToDrop","TableNameToDrop2","TableNameToDrop3"])->get_query_string();`

**The query Returned is:**

 `DROP TABLE IF EXISTS TableNameToDrop, TableNameToDrop2, TableNameToDrop3`
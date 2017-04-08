# At this time there are two classes, a testClass.php and a QueryBuilder.php ; at this time the only one we are currently working on is testClass.php - and that's what the documentation will be following.

## DDL Statements that can be used:
 * CREATE
 * ALTER
 * DROP

## DML Statements that can be used:
 * SELECT
 * UPDATE
 * INSERT
 * DELETE

the dml statements at the start of this document had not been fully implemented, but should be shortly and I will update the pages accordingly.

** Declare a new testQueryBuilder instance: **
`$qb = new testQueryBuilder($host, $database, $dbuser, $dbuserpw);`

** If you mean to use table prefixes you can then call: **
`$qb->setDBPrefix("test_");`

Now that you have got the connection set up, you can now start the query building process. Just a few notes before we begin. As mentioned in the readme, mysql server variants must be used with this class, other servers will not connect.
The other thing, to encapsulate a string, you will need to self-escape the string quotes. `"\"$string\""` will print out "stringValue" in the query string. I will be adding a swapper to swap "" for '' for the database string specification.

** Other useful functions: **
 *   `get_db_version()` : returns a string that uppercase 5 chars of the version name.
 *   `checkConnection()` : returns an integer 1 or 0, 1 for true, 0 for false.

** ModuleChanging feature: **
All modules in the query builder currently under development now support module chaining to build the query.
To chain modules `function1( )->function2( )->function3( )->resultfunction( )`

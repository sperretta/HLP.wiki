# Commands
ALTER TABLE table_name ADD column datatype;

_ALTER TABLE adds columns to a table_

SELECT column_name(s) FROM table_name WHERE column1 = value1 AND column2 = value2;

_AND combines two conditions_

SELECT column_name AS 'Alias' FROM table_name;

_Returns column with 'alias' as name_

SELECT AVG(column_name) FROM table_name;

_Get average of column_

SELECT column_name(s) FROM table_name WHERE column_name BETWEEN value1 AND value2;

_Get results inside range_

SELECT column_name(s) FROM table_name LIMIT number;

SELECT MAX(column_name) FROM table_name;

SELECT MIN(column_name) FROM table_name;

SELECT column_name FROM table_name WHERE column_name = value1 OR column_name = value2;

SELECT column_name FROM table_name ORDER BY column_name ASC|DESC

SELECT column_name(s) FROM table1 LEFT JOIN table2 ON table1.column_name = table2.column_name;

SELECT ROUND(column_name, integer) FROM table_name;

SELECT column_name FROM table_name;

SELECT DISTINCT column_name FROM table_name;

SELECT SUM(column_name) FROM table_name;

UPDATE table_name SET some_column = some_value WHERE some_column = some_value;

SELECT column_name(s) FROM table_name WHERE column_name operator value;

# Sources
https://www.codecademy.com/articles/sql-commands?r=master
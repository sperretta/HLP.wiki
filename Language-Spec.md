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

_Get limited number of rows_

SELECT MAX(column_name) FROM table_name;

_Get max value of column_

SELECT MIN(column_name) FROM table_name;

_Get min value of column_

SELECT column_name FROM table_name WHERE column_name = value1 OR column_name = value2;

_Get columns with filtered rows_

SELECT column_name(s) FROM table_name ORDER BY column_name ASC|DESC;

_Get columns, order by a particular column_

SELECT column_name(s) FROM table1 LEFT JOIN table2 ON table1.column_name = table2.column_name;

_Join two tables_

SELECT ROUND(column_name, integer) FROM table_name;

_Round to that many decimal places_

SELECT column_name FROM table_name;

_Select_

SELECT DISTINCT column_name FROM table_name;

_Only want distinct values in the column_

SELECT SUM(column_name) FROM table_name;

_Sum column_

UPDATE table_name SET some_column = some_value WHERE some_column = some_value;

_Update row in column_

SELECT column_name(s) FROM table_name WHERE column_name operator value;

_Filter rows_

# Specification
(Extended BNF)

_statement_ ::=
> _select_ | _alter_ | _update_ | _set_ | _declare_

> ;

_select_ ::=
> SELECT _column_name_list_

> FROM _table_name_list_

> [ WHERE _conditions_list_ ]

> [ ORDER BY _order_list_ ]

> [ LIMIT _number_rows_ [ OFFSET _offset_rows_ ] ]

_column_name_list_ ::=
> _column_name_ { , _column_name_ }

_column_name_ ::=
> \<string\>

_table_name_list_ ::=
> _table_name_ { , _table_name_ }

_table_name_ ::=
> \<string\>

_conditions_list ::=
> _conditions_ { AND | OR _conditions_ }

_conditions_ ::=
> _column_name_ _operator_ _column_value_ { , _column_name_ _operator_ _column_value_ }

_operator_ ::=
> = | \<\> | \> | \< | \>= | \<=

_order_list_ ::=
> _column_name_ ASC|DESC { , _column_name_ ASC|DESC}

_number_rows_ ::=
> \<int\>

_offset_rows_ ::=
> \<int\>

_alter_ ::=
> ALTER TABLE _table_name_

> _add_columns_ | _modify_columns_ | _remove_columns_ | _rename_columns_ | _rename_table_

_add_columns ::=
> ADD _column_type_list_

_modify_columns_ ::=
> MODIFY _column_type_list_

_remove_columns_ ::=
> DROP COLUMN _column_name_list_

_rename_table_ ::=
> CHANGE COLUMN _old_column_name_ TO _new_column_name_

_rename_table_ ::=
> RENAME TO _new_table_name_

_column_type_list_ ::=
> _column_name_ _type_

> | (_column_name_ _type_ { , _column_name_ _type_ })

_old_column_name_ ::=
> \<string\>

_new_column_name_ ::=
> \<string\>

_new_table_name_ ::=
> \<string\>

_update_ ::=
> UPDATE _table_name_

> SET _set_column_list_

> [ WHERE _conditions_list_ ]

_set_column_list_ ::=
> _column_name_ = _column_value_ { , _column_name_ = _column_value_ }

_column_value_ ::=
> \<column contents type\>

_set_ ::=
> SET _varName_ = _select_ | _value_ | _operation_ // Where RHS type matches _varName_ type

_declare_ ::=
> DECLARE _varName_ _type_

_operation_ ::=
> _select_ | _value_ | _varName_ maths_operator _select_ | _value_ | _varName { maths_operator _select_ | _value_ | _varName_

maths_operator ::=
> + | - | * | /

_varName_ ::=
> \<string\>

_value_ ::=
> \<varName type\>

_type_ ::=
> \<string\>

# Sources
https://www.codecademy.com/articles/sql-commands?r=master

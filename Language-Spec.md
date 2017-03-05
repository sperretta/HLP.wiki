# Further details
See [[AST Format Page|Abstract-Syntax-Tree-Format]]

# Specification
(Extended BNF)

_Statement_ ::=
> _Select_ | _Insert_ | _Update_ | _Set_ | _Declare_ | _Delete_ | _Create_

> ;

_Select_ ::=
> SELECT _ColumnNameWrappedList_

> FROM _TableNameList_

> [ WHERE _ConditionsList_ ]

> [ ORDER BY _OrderList_ ]

> [ LIMIT _NumberRows_ [ OFFSET _OffsetRows_ ] ]

_Insert_ ::=
> INSERT INTO _TableName_

> [(_ColumnNameList_)]

> VALUES (_ValueList_)

_delete_ ::=
> DELETE FROM _table_name_

> WHERE [condition]

_column_name_wrapped_list_ ::=
> _column_name_wrapped { , _column_name_wrapped_ }

_column_name_wrapped ::=
> _column_function_ ( _column_name_ )

> | _column_name_

> | _column_name_ AS '_alias_name_'

_alias_name_ ::=
> \<string\>

_column_function_ ::=
> AVG | MAX | MIN | SUM | ROUND //Note ROUND has two arguments (2nd being an integer)

_column_name_list_ ::=
> _column_name_ { , _column_name_ }

_column_name_ ::=
> \<string\>

_table_name_list_ ::=
> _table_name_ { , _table_name_ }

_table_name_ ::=
> \<string\>

_conditions_list_ ::=
> _conditions_ { AND | OR _conditions_ }

> | BETWEEN _value_ AND _value_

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

> | (_column_name_ _type_ { , _column_name_ _type_ })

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
> _select_ | _value_ | _varName_ maths_operator_ _select_ | _value_ | _varName { _maths_operator_ _select_ | _value_ | _varName_

_maths_operator_ ::=
> + | - | * | /

_varName_ ::=
> \<string\>

_value_ ::=
> \<varName type\>

_type_ ::=
> \<string\>

_create_ ::=
> CREATE TABLE \<table_name\> (

> \<column_name\> \<type\>

> {, \<column_name\> \<type\>}

> )

# Potential Enhancements

**Improved** _statement_ ::=
> _select_ | _alter_ | _insert_ | _update_ | _set_ | _declare_ | _delete_

> ;

**Improved** _select_ ::=
> SELECT [ DISTINCT ] _column_name_wrapped_list_

> FROM _table_name_list_

> [ _join_option_ ]

> [ WHERE _conditions_list_ ]

> [ ORDER BY _order_list_ ]

> [ LIMIT _number_rows_ [ OFFSET _offset_rows_ ] ]

_join_option_ ::=
> _join_type_ _table_name_

> ON _conditions_list_

_join_type_
> [ INNER ] JOIN

> | LEFT [ OUTER ] JOIN

> | RIGHT [ OUTER ] JOIN

> | FULL [ OUTER ] JOIN

_alter_ ::=
> ALTER TABLE _table_name_

> _add_columns_ | _modify_columns_ | _remove_columns_ | _rename_columns_ | _rename_table_

_add_columns_ ::=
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

_old_column_name_ ::=
> \<string\>

_new_column_name_ ::=
> \<string\>

_new_table_name_ ::=
> \<string\>

# Sources
https://www.codecademy.com/articles/sql-commands?r=master

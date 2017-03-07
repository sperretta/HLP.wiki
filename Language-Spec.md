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

_Update_ ::=
> UPDATE _TableName_

> SET _SetColumnList_

> [ WHERE _ConditionsList_ ]

_Set_ ::=
> SET _varName_ = _Select_ | _Value_ | _Operation_ // Where RHS type matches _varName_ type

_Declare_ ::=
> DECLARE _varName_ _type_

_Delete_ ::=
> DELETE FROM _TableNameList_

> WHERE [_ConditionsList_]

_Create_ ::=
> CREATE TABLE _TableName_

> (_ColumnTypeList_)

_SetColumnList_ ::=
> _ColumnName_ = _Value_ { , _ColumnName_ = _Value_ }

_OrderList_ ::=
> _ColumnName_ ASC|DESC

_ValueList_ ::=
> _Value_ { , _Value_}

_TableNameList_ ::=
> _TableName_ { , _TableName_ }

_ColumnNameWrappedList_ ::=
> _ColumnNameWrapped_ { , _ColumnNameWrapped_ }

_ColumnNameList_ ::=
> _ColumnName_ { , _ColumnName_ }

_ColumnNameWrapped_ ::=
> _ColumnFunction_ ( _ColumnName_ )

> | _ColumnName_

> | _ColumnName_ AS '_AliasName_'

_ColumnTypeList_ ::=
> _ColumnName_ _type_ { , _ColumnName_ _type_ }

_ConditionsList_ ::=
> _Condition_ { AND | OR _Condition_ }

_Conditions_ ::=
> _ColumnName_ _Operator_ _ColumnValue_ { , _ColumnName_ _Operator_ _ColumnValue_ }

_Value_ ::=
> \<int\> | \<float\> | \<byte\> | \<bool\> | \<string\> | _varName_

_Condition_ ::=
> _ColumnName_ | _Operator_ | _Value_

_TableName_ ::=
> \<string\>

_ColumnName_ ::=
> \<string\>

_Operation_ ::=
> _OperationItem_ { _MathsOperator_ _OperationItem_ }

_OperationItem_ ::=
> _Select_ | _Value_

_AliasName_ ::=
> \<string\>

_ColumnFunction_ ::=
> AVG | MAX | MIN | SUM | ROUND //Note ROUND has two arguments (2nd being an integer)

_Operator_ ::=
> = | \<\> | \> | \< | \>= | \<=

_NumberRows_ ::=
> \<int\>

_OffsetRows_ ::=
> \<int\>

_ColumnValue_ ::=
> \<column contents type\>

_MathsOperator_ ::=
> + | - | * | /

_varName_ ::=
> \<string\>

_type_ ::=
> \<string\>

# Potential Enhancements
Note: Old formatting.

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

_old_column_name_ ::=
> \<string\>

_new_column_name_ ::=
> \<string\>

_new_table_name_ ::=
> \<string\>

_ConditionsList_ ::=
> _Condition_ { AND | OR _Condition_ }

> | BETWEEN _value_ AND _value_

_OrderList_ ::=
> _ColumnName_ ASC|DESC { , _ColumnName_ ASC|DESC}

# Sources
https://www.codecademy.com/articles/sql-commands?r=master

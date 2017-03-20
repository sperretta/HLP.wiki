* Each database contains a linked list where the nodes correspond to its tables. Each node consists of 
    * a table (linked list of rows)
    * a table name 
    * a (regular) list of (column name, column datatype) tuples
    * a pointer to the next table
* Each table contains a linked list where the nodes correspond to its rows. Each node consists of 
    * a row (linked list of cells)
    * a pointer to the next row
* Each row consists of a doubly linked list where the nodes correspond to its cells. Each cell consists of 
    * a column name
    * a value
    * a pointer to the previous cell 
    * a pointer to the next cell

Values are stored as a DU of options. That allows us to have ungiven parameters. 
The types accepted are string (up to 255 characters) , byte (8 bit), int (32 bit), float (64 bit) and boolean.

To start with, the data will be saved as strings, with each row being a line.

